# 따라 해요 · H&M 미션 구현

Kaggle에서 [표본 추출 노트북](../notebooks/prepare_hm_sample.ipynb)을 실행해 표본을 만들고, 로컬에서 [분석 노트북](../notebooks/analysis_report.ipynb)을 실행해 상품 피처와 고객 세그먼트를 얻습니다. 각 단계에서 안내한 셀을 실행한 뒤, 바로 아래 코드로 그 셀이 하는 일을 따라가세요. `data/raw/hm/`에 표본이 이미 있으면 2단계부터 시작합니다.

## 1. 원본에서 표본 ZIP 만들기

Kaggle에서 H&M 데이터를 연결하고 표본 추출 노트북을 위에서부터 실행합니다. 거래 CSV는 기본 25만 행씩 두 번 읽습니다. 첫 순회에서 유효 고객과 마지막 유효 거래일을 찾고 고정 시드로 고객을 선택합니다. 두 번째 순회에서 선택 고객의 거래를 CSV로 이어 쓰고, 거래에 등장한 상품에서 이미지를 추출합니다.

```python
pd.read_csv(path, usecols=TRANSACTION_COLUMNS, dtype="string", chunksize=chunk_size)
chosen_customers = choose(customers, max_customers, seed)
sample.to_csv(sample_csv, mode="a", header=transaction_count == 0, index=False)
chosen_images = choose(image_paths, max_images, seed)
archive.write(work / name, name)
```

생성된 `hm_sample.zip`을 풀어 거래 CSV, 상품 CSV, `sample_manifest.json`, `images/`가 `data/raw/hm/` 아래에 오게 둡니다. 추출 기록의 마지막 유효 거래일은 5단계에서 RFM 기준일로 다시 씁니다. [청크 읽기](../notebooks/prepare_hm_sample.ipynb?plain=1#L120) · [실행 셀](../notebooks/prepare_hm_sample.ipynb?plain=1#L343)

## 2. 거래를 읽고 상품 정보 붙이기

분석 노트북의 `In [1]`에서 `DataAnalyzer`와 입력 경로를 준비한 뒤 `In [2]`를 실행합니다. 거래를 읽어 기간·채널과 유효성 조건에 맞는 행을 남기고, `article_id`로 상품명과 상품 유형을 붙입니다.

```python
analyzer = DataAnalyzer(DATA / "transactions_sample.csv")
analyzer.load_data(required_columns=["customer_id", "article_id", "t_dat", "price", "sales_channel_id"], date_columns=["t_dat"])
analyzer.validate_transactions(start=SETTINGS["start_inclusive"], end=SETTINGS["end_exclusive"], channel_col="sales_channel_id", channel=SETTINGS["sales_channel"])
analyzer.join_products(DATA / "articles_sample.csv")
```

클래스를 열어 보면 `load_data()`의 핵심은 첫 줄, `join_products()`의 핵심은 두 번째 줄입니다. CSV를 읽을 때 ID의 앞자리 0을 보존하고, 왼쪽 조인으로 상품 정보가 없는 거래도 남깁니다. 이후 `analyzer.df`는 거래 표, `analyzer.products`는 상품당 한 행인 표입니다.

```python
loaded = pd.read_csv(self.data_path, dtype=types)
joined = working.merge(products, on=key, how="left", sort=False, validate="many_to_one")
```

[분석 셀](../notebooks/analysis_report.ipynb?plain=1#L679) · [CSV 읽기](../src/pipeline.py#L43) · [상품 조인](../src/pipeline.py#L64)

## 3. 상품명과 이미지를 숫자로 바꾸기

`In [3]`을 실행합니다. 상품명에서 글자 수와 단어 수를 만들고, 이미지는 픽셀 평균과 표준편차로 요약합니다. 생성한 값은 상품 ID로 거래 표에도 연결됩니다.

```python
analyzer.extract_text_features("prod_name")
analyzer.extract_image_features(image_dir=DATA / "images", image_size=SETTINGS["image_size"], batch_size=SETTINGS["batch_size"], advanced=True, histogram_bins=8)
```

이미지 계산에서는 NumPy 배열의 첫 축에 이미지들이 놓입니다. 높이·너비·색상 축만 줄이면 이미지마다 평균과 표준편차가 하나씩 남습니다.

```python
means[positions] = batch.mean(axis=(1, 2, 3))
stds[positions] = batch.std(axis=(1, 2, 3), ddof=0)
```

[분석 셀](../notebooks/analysis_report.ipynb?plain=1#L1035) · [픽셀 평균·표준편차](../utils/image_features.py#L128)

## 4. 분포를 살펴볼 분석용 값 만들기

`In [4]`를 실행합니다. 상품 표 사본에서 대치 대상인 이미지 피처 결측값을 상품 유형별 평균으로 채웁니다. 해당 유형에 관측값이 없으면 전체 관측 평균을 쓰고, 애초에 이미지 표본에 뽑히지 않은 상품은 결측으로 둡니다. 거래금액의 IQR 경계 밖 값은 보정 사본 `clipped_amount`에서 경계값으로 바꿉니다. RFM과 월별 금액 집계에는 원금액을 씁니다.

```python
imputer.handle_missing_values(group_col="product_type_name", columns=["image_mean_eda", "image_std_eda"], eligible=products.image_status != "not_sampled")
clipped_amount = analyzer.clip_outliers("price", threshold=SETTINGS["iqr_threshold"])
```

[결측치 대치](../notebooks/analysis_report.ipynb?plain=1#L1314) · [IQR 보정](../src/pipeline.py#L189)

## 5. 구매 패턴으로 고객 그룹 나누기

`In [5]`를 실행합니다. 거래를 고객당 한 행으로 모아 마지막 구매일부터 기준일까지의 일수(Recency), 서로 다른 구매일 수(Frequency), 구매금액 합계(Monetary)를 구합니다. RFM 점수와 분류 규칙으로 세그먼트를 배정하고, `profile`에서 그룹별 고객 비중과 구매금액 비중을 비교합니다.

```python
rfm = analyzer.calculate_rfm("customer_id", "t_dat", "price", reference_date=manifest["reference_date"])
profile = analyzer.profile_segments(rfm)
```

[분석 셀](../notebooks/analysis_report.ipynb?plain=1#L1491) · [고객 그룹 표](../README.md#실제-고객-그룹-요약)

## 6. 기술통계와 상관으로 관계 읽기

`In [6]`을 실행합니다. 금액과 상품명 피처의 평균·중앙값·표준편차를 비교합니다. 상품 단위로는 관측 이미지의 평균 밝기와 픽셀 표준편차, 고객 단위로는 구매일 수와 금액 합계의 상관을 각각 계산합니다.

```python
statistics = analyzer.summarize(["price", "prod_name_length", "prod_name_word_count"])
pair_correlation(products.loc[products.image_status == "ok"], "image_mean", "image_std")
pair_correlation(rfm, "Frequency", "Monetary")
```

[분석 셀](../notebooks/analysis_report.ipynb?plain=1#L1732)

## 7. 차트 여섯 장으로 분포와 변화 보기

`In [7]`을 실행합니다. 월별 원금액 합계를 만든 뒤 거래 표, 상품 표, 고객 표를 각각 맞는 차트에 전달합니다.

```python
monthly = monthly_amount(analyzer.df, "t_dat", "price", SETTINGS["start_inclusive"], SETTINGS["end_exclusive"])
figures = make_figures(analyzer.df, clipped_amount, products, rfm, profile, monthly)
```

아래 순서대로 금액 분포, IQR 보정 전후, 그룹별 고객 수, 고객 RFM 상관, 상품 이미지 피처, 월별 구매금액 변화를 봅니다.

```python
ax.hist(transactions["price"], bins=35, color="#306b9b", edgecolor="white")
ax.boxplot([transactions["price"].to_numpy(), clipped_amount.to_numpy()], tick_labels=["Raw", "IQR clipped"])
ax.bar(profile.index, profile.Customers, color="#306b9b")
sns.heatmap(corr, annot=True, fmt=".2f", vmin=-1, vmax=1, cmap="vlag", ax=ax)
ax.scatter(observed.image_mean, observed.image_std, alpha=.65, s=20, color="#306b9b")
ax.plot(monthly.index, monthly.to_numpy(), marker="o", color="#306b9b")
```

[분석 셀](../notebooks/analysis_report.ipynb?plain=1#L1998) · [차트 작성 함수](../utils/reporting.py#L35)

## 8. 고객 그룹 표에서 실행 아이디어 고르기

`In [8]`을 실행합니다. VIP는 고객의 27.0%이며 관측 구매금액의 52.3%를 차지합니다. 이 차이에서 VIP 유지 실험을 제안합니다. 구매일 수 중앙값이 1일인 New에는 다음 구매 안내를, 마지막 구매 후 일수 중앙값이 60일인 Churned에는 재구매 안내를 제안합니다.

```python
insights = write_insights(profile, manifest["reference_date"], OUTPUT / "insights.md")
```

[분석 셀](../notebooks/analysis_report.ipynb?plain=1#L2165) · [비즈니스 인사이트](../README.md#비즈니스-인사이트)
