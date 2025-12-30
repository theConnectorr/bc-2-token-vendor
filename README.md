# Token Vendor Challenge - Speedrun Ethereum

Bài tập môn Blockchain: Xây dựng hệ thống mua bán Token (Vendor Machine) theo tiêu chuẩn ERC-20.
**Sinh viên:** 22120165 - Lê Anh Khôi

## 🛠 Tech Stack

- **Framework:** Scaffold-ETH 2
- **Blockchain:** Optimism Sepolia (Testnet)
- **Frontend:** Next.js & TailwindCSS
- **Smart Contracts:** Solidity (Hardhat)
- **Tooling:** Vercel (Deployment)

## 🌟 Tính năng chính (Key Features)

Dự án bao gồm 2 Smart Contracts chính tương tác với nhau:

1.  **YourToken (GLD):** Một ERC-20 Token tiêu chuẩn.
2.  **Vendor:** Máy bán hàng tự động cho phép:
    - **Buy Tokens:** Người dùng gửi ETH để mua Token (Tỷ lệ: 1 ETH = 100 Tokens).
    - **Sell Tokens:** Người dùng bán lại Token lấy ETH.
    - **Approve Pattern:** Áp dụng cơ chế bảo mật ERC-20 (User phải `Approve` cho Vendor trước khi `Sell`).
    - **Withdraw:** Chủ sở hữu (Owner) có thể rút toàn bộ ETH lợi nhuận về ví.

## 🚀 Hướng dẫn chạy chương trình (How to run)

### 1. Cài đặt (Installation)

Yêu cầu: Node.js (>= 20.17.0) và Yarn.

```bash
git clone https://github.com/theConnectorr/bc-2-token-vendor
cd bc-2-token-vendor
yarn install
```

````

### 2. Cấu hình môi trường (Environment)

Tạo file `.env` trong thư mục `packages/nextjs/` và điền Alchemy API Key:

```env
NEXT_PUBLIC_ALCHEMY_API_KEY=your_alchemy_api_key

```

### 3. Deploy Smart Contract

Hệ thống sẽ deploy contract `YourToken` trước, sau đó deploy `Vendor` và chuyển quyền sở hữu cũng như chuyển token cho Vendor.

```bash
# 1. Tạo ví deployer (nếu chưa có)
yarn generate

# 2. Kiểm tra số dư (đảm bảo ví deployer có ETH Optimism Sepolia)
yarn account

# 3. Deploy lên mạng
yarn deploy --network optimismSepolia --reset

```

### 4. Kiểm thử (Testing)

Dự án đã vượt qua toàn bộ các test case logic mua/bán và bảo mật.

```bash
yarn test

```

### 5. Chạy Frontend

```bash
yarn start

```

Truy cập `http://localhost:3000` để tương tác với ứng dụng.

### 6. Verify Contract

```bash
yarn verify --network optimismSepolia

```

## 📸 Minh chứng hoàn thành (Evidence)

### 1. Live Demo

- **Website URL:** https://challenge-token-vendor-theconnectors-projects.vercel.app/
- **Vendor Contract:** https://sepolia-optimism.etherscan.io/address/0xcFb62B61Fd42446d4F32419ef502abEd18f51f62

### 2. Quy trình "Sell Tokens" (Điểm nhấn kỹ thuật)

Để bán Token, người dùng cần thực hiện 2 bước (UI đã xử lý):

1. **Approve:** Cấp quyền cho Contract Vendor được phép sử dụng số dư Token của User.
2. **Sell:** Vendor gọi hàm `transferFrom` để thu hồi Token và trả lại ETH.

---

**Disclaimer:** Dự án này là bài tập thực hành giáo dục, chạy trên mạng thử nghiệm (Testnet).
````
