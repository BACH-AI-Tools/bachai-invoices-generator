# Invoices Generator MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Invoices Generator API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-invoices_generator`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Invoices Generator API。

- **PyPI 套件名**: `bach-invoices_generator`
- **版本**: 1.0.0
- **傳輸協定**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-invoices_generator
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-invoices_generator bach_invoices_generator

# 或指定版本
uvx --from bach-invoices_generator@latest bach_invoices_generator
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-invoices_generator

# 运行（命令名使用下划线）
bach_invoices_generator
```

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-invoices_generator": {
      "command": "uvx",
      "args": ["--from", "bach-invoices_generator", "bach_invoices_generator"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-invoices_generator": {
      "command": "uvx",
      "args": ["--from", "bach-invoices_generator", "bach_invoices_generator"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `generate_invoice`

Quickly generate invoices through a REST API endpoint

**端点**: `GET /generate-invoice`


**参数**:

- `number` (string) *必需*: Represents the invoice number

- `buyer_company_name` (string) *必需*: The company name of the buyer entity. It can also be just a simple name of a person in case the buyer is not a company.

- `buyer_tax_number` (string): The tax number of the buyer's company. This field is not mandatory.

- `buyer_vat_number` (string): The VAT number of the buyer's company. This field is not mandatory.

- `buyer_address` (string): The address of the buyer entity. This field is not mandatory.

- `seller_company_name` (string) *必需*: The company name of the seller entity. This can be a person's name as well, in case the seller is not a company.

- `seller_tax_number` (string): The tax number of the seller's company. This field is not mandatory.

- `seller_vat_number` (string): The VAT number of the seller's company. This field is not mandatory.

- `seller_address` (string): The address of the seller. This field is not mandatory.

- `seller_bank_name` (string): The bank name of the account of the seller. This field is not mandatory.

- `seller_bank_account` (string): The bank account of the seller, where the payment will be made. This field is not mandatory.

- `services` (string) *必需*: A JSON representing the services, and their prices that will be written on the invoice. The JSON is using the following format: [{\\\\\\\"name\\\\\\\": \\\\\\\"My Service\\\\\\\", \\\\\\\"price\\\\\\\": \\\\\\\"30\\\\\\\", \\\\\\\"units\\\\\\\": \\\\\\\"Hours\\\\\\\", \\\\\\\"discount\\\\\\\": \\\\\\\"1000\\\\\\\", \\\\\\\"quantity\\\\\\\": \\\\\\\"1000\\\\\\\"}] The JSON is an array. Each element of the array represents a service. Each service is a JSON object with the following properties: nam

- `tax` (number) *必需*: The tax percentage aplied to the invoice.

- `shipping` (number): The amount to be paid for shipping. This field is not mandatory.

- `service_fee` (number): A service fee to add on the invoice. This field is not mandatory.

- `currency` (string) *必需*: The currency in which the prices will be shown on the invoices. It can be any 3 letter currency code. If the code is not recognized then it will be simply displayed directly.

- `date` (string) *必需*: The date of the invoice

- `due_date` (string): The due date of the invoice. This field is not mandatory.

- `logo` (string): A logo to display on the top left corner of the invoice. This field is not mandatory.

- `locale` (string): The language of the invoice. Accepted languages are: 'en' => 'English', 'nl' => 'Dutch', 'de' => 'German', 'es' => 'Spanish', 'fr' => 'French', 'it' => 'Italian', 'pl' => 'Polish', 'pt_BR' => 'Brazilian Portuguese', 'ro' => 'Romanian',



---



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
