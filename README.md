# PhonePe-Transactions-Analytics-Dashboard

<img width="1062" height="595" alt="Screenshot 2026-07-16 182323" src="https://github.com/user-attachments/assets/50f95e80-98e9-4e9d-904e-5761a06cabda" />

<img width="1067" height="594" alt="Screenshot 2026-07-16 182412" src="https://github.com/user-attachments/assets/37415995-9de4-46e1-8ad0-d1ec2228ba8e" />

<img width="1064" height="597" alt="Screenshot 2026-07-16 182433" src="https://github.com/user-attachments/assets/ea7c398a-a252-4420-874a-7a0e43668359" />

<img width="1065" height="597" alt="Screenshot 2026-07-16 182453" src="https://github.com/user-attachments/assets/58824659-80b2-4f5e-aaba-c0bd98034f79" />

<img width="1069" height="596" alt="Screenshot 2026-07-16 182524" src="https://github.com/user-attachments/assets/398e0baa-7619-4b94-b809-1e9ad51ee9ab" />

Data analysis project on a PhonePe-style fintech transactions dataset, covering user activity, payments, and financial services, visualized in Power BI.

## Dataset
Multi-table dataset (Excel workbook) with 6 sheets:

| Sheet | Rows | Description |
|---|---|---|
| All_Users | 107,658 | User ID, name, age, join date |
| All_Transactions | 300,000 | Master transaction log across all services |
| Recharge_Bills | 50,000 | Mobile/bill recharge transactions |
| Money_Transfer | 150,000 | Peer-to-peer money transfer transactions |
| Loans | 50,000 | Loan transactions |
| Insurance | 50,000 | Insurance premium transactions |

Each transaction table includes amount, date, payment status, and status reason.

## Project Structure
```
├── dashboard/
│   └── phonepe.pbix                     # Power BI dashboard
├── data/
│   └── Phonepe-Final-Dataset.xlsx       # Source dataset (all sheets)
└── README.md
```

## What's Covered
- **Power BI**: Dashboard analyzing transaction volume and value across services (recharges, transfers, loans, insurance), user demographics, and payment success/failure rates

## Tools Used
Power BI · Excel

## Author
Mayank Ahir
[LinkedIn](https://www.linkedin.com/in/mayank-ahir-4514a537b) · [GitHub](https://github.com/mayankahir1717)
