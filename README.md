 # Supply Chain Demurrage & Shipment Delay Analysis (Power BI)

## 📌 Project Overview
An end-to-end Power BI analytics project examining shipment delays, demurrage and delay losses, port performance, and supplier reliability across a multi-page interactive dashboard (**Executive Summary**, **Operation**, and **Supplier Decision**) to help reduce financial losses and guide supplier decisions.

## 📂 Dataset & Tools
- **Data Source:** Supply Chain & Shipment Delay Dataset
- **Tools Used:** Power BI (Power Query, Data Modeling, DAX, Data Visualization)
- **Data Cleaning:** Handled missing and duplicate records, standardized date formats and currency values, and structured the data model before building the dashboard.

## 📊 Key Insights & KPIs
- **Total Shipments:** 1K (1,185 delivered shipments in supplier scorecard)
- **Delayed Shipments & Delay Rate:** 315 delayed shipments (**26.63%** delay rate)
- **Average Delay Days:** 5.30 days
- **Delay Loss:** $1.10M (**Profit at Risk:** $680.98K | **Net Profit After Delay:** $9.04M)
- **Simulated Delay Loss (Supplier Decision):** $1.012M (Simulated Ratio: 0.10)
- **Top Delay Drivers & Ports:** Highest delay rates occur in **Port of Shanghai**, **Port of Ningbo**, and **Port of Sokhna**, while **Sea Freight** accounts for the largest volume of shipments and delays.
- **Top Delay Loss Suppliers:** **DragonTech Industrial** and **SinoGlobal Exports** lead in delay loss.

## 🖼️ Dashboard Preview
- **Executive Summary:** Overview of shipment volume, delay rate, average delay days, delay loss, profit at risk, monthly trends, and delay loss by supplier.
- **Operation:** Shipment delay breakdown by shipping mode (**Sea Freight**, **Air Freight**, **Land Freight**), delay rate by port, and port locations.
- **Supplier Decision:** Delay loss simulation, supplier profit vs. delay loss comparison, affected customers, and supplier scorecard.

*(Upload your dashboard screenshots to the repository and update the image paths below if needed)*
![Executive Summary](<img width="1311" height="714" alt="Screenshot 2026-12-04 105529" src="https://github.com/user-attachments/assets/e84bdc13-0ca8-4ff6-a6ff-ca2f6b51769f" />
)
![Operation](<img width="1325" height="761" alt="Screenshot 2026-12-04 105636" src="https://github.com/user-attachments/assets/9526743c-76f9-4d94-ac35-47cc33e229ca" />
)
![Supplier Decision](<img width="1303" height="744" alt="Screenshot 2026-12-04 105706" src="https://github.com/user-attachments/assets/11014670-0e0d-40e7-acfb-18c7e01f9f93" />
)

## 💡 Recommendations
1. **Prioritize High-Delay Ports & Sea Freight:** Focus monitoring and early documentation on high-delay-rate ports (such as Shanghai, Ningbo, and Sokhna) and Sea Freight shipments where delay volume is highest.
2. **Manage High-Loss Suppliers:** Review SLAs and risk exposure with suppliers generating the highest delay losses (such as DragonTech Industrial and SinoGlobal Exports) and monitor reliability sample sizes in the Supplier Scorecard.
3. **Proactive Delay Mitigation:** Track monthly delay spikes and shipments approaching free-time/delay thresholds to protect profit margins and reduce profit at risk.

## 👥 Team Members
- **Maha Mostafa Abu elmakarem** – Team Leader, Dashboard
- **Abdulrahman Ahmed Abdulmohsen Yasen** – Data Modeling
- **Dina Hussein Mohamed Elkareh** – Data Cleaning
- **Donia Mohamed El_sayed Farag** – Data Cleaning, Data Visualization
- **Rahma Ahmed Hassan Abo El hassan** – DAX
- **Atef Arafa Qotb Ibrahem** – Data Cleaning
-
