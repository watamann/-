# テスト

tests/e2e/
│
├── pages/                  # 画面要素・操作の共通化
│   ├── LoginPage.ts        # ID入力・ログインボタン押下
│   ├── BasicInfoPage.ts    # 基本情報の要素取得・操作
│   └── ContractPage.ts     # 契約情報の要素取得・操作
│
├── flows/                  # 一連の操作・共通検証
│   ├── loginFlow.ts        # ログイン・遷移成功確認
│   └── openCustomerFlow.ts # 顧客検索・顧客画面への遷移
│
├── fixtures/               # テストの事前準備・後処理
│   └── auth.fixture.ts     # ログイン済み状態の提供
│
├── features/               # 機能別テスト
│   ├── login.spec.ts       # 正常系・異常系
│   ├── basic-info.spec.ts  # 正常系・異常系
│   └── contract.spec.ts    # 正常系・異常系
│
└── scenarios/              # 領域横断・業務シナリオテスト
    ├── customer-flow.spec.ts # 正常系・異常系
    └── payment-flow.spec.ts  # 正常系・異常系