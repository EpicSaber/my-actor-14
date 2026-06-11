[My Actor 14](https://apify.com/moving_beacon-owner1/my-actor-14?fpr=data)

# **✨ Crypto Data Scraper on Apify ✨**

Welcome to the **Crypto Data Scraper**! This actor allows you to effortlessly retrieve cryptocurrency market data from **KuCoin**, including both **historical OHLCV data** and **real-time prices**. All the data is automatically stored in an **Apify dataset**, making it easy to analyze, visualize, or use in your projects.

---

## 🌟 **Features**

- **🕰️ Historical Data Scraping**

Fetch **OHLCV data** (Open, High, Low, Close, Volume) for any cryptocurrency pair and specified timeframes (e.g., `BTC/USDT`, `15m`, `1h`, `1d`).
- **💸 Real-time Price Fetching**

Get the **current market price** for any cryptocurrency pair at the moment.
- **💾 Easy Data Storage**

All data is stored in an **Apify dataset**, which is ready for you to access, analyze, or visualize.
- **💎 Scrape Data for All Coins**

This actor allows you to scrape data for **all available coins** on **KuCoin**.

---

## 🚀 **How to Use**

### **1. Set Your Input Parameters**

Before running the actor, customize your inputs based on what data you want to fetch. You can specify:

- **symbol**: The cryptocurrency pair you want data for (e.g., `BTC/USDT`).
- **timeframe**: The timeframe for the OHLCV data (e.g., `15m`, `1h`, `1d`).
- **data_limit**: The number of data points you want to retrieve (default is `100`).

**Example Input**:

```
{
  "symbol": "BTC/USDT",
  "timeframe": "1h",
  "data_limit": 100
}
```

You can also scrape data for all coins, simply leave the **symbol** blank or use a wildcard like `"*"`.

### **2. Run the Actor**

- Once you’ve set your input parameters, **run the actor**.
- The actor will automatically retrieve the requested **historical OHLCV data** and the **current market price** for the specified cryptocurrency pair.
- It will then store all the data in an **Apify dataset** for you to access at any time.

### **3. Access Your Results**

- After the actor completes, visit your **Apify dataset** to view the historical data and the current price of the cryptocurrency pair you requested.

---

## 💥 **Top 10 Coins on KuCoin (Examples)**

Here are 10 popular cryptocurrency pairs you can fetch data for:

1. **BTC/USDT** - Bitcoin to Tether
2. **ETH/USDT** - Ethereum to Tether
3. **XRP/USDT** - XRP to Tether
4. **ADA/USDT** - Cardano to Tether
5. **DOGE/USDT** - Dogecoin to Tether
6. **SOL/USDT** - Solana to Tether
7. **LTC/USDT** - Litecoin to Tether
8. **DOT/USDT** - Polkadot to Tether
9. **AVAX/USDT** - Avalanche to Tether
10. **TRX/USDT** - TRON to Tether

You can easily replace these symbols in the actor to fetch data for any of these pairs or any other available pairs.

---

## 🌐 **API Integration**

You can also use the **Apify API** to interact with this actor, automating your requests and seamlessly integrating it into your existing systems.

---

## 📝 **Notes**

- The actor fetches data from **KuCoin**, so the cryptocurrency pair you request must be available on this exchange.
- All data is saved in the **Apify Dataset**, and you can access or download it for further analysis or visualization.

---

## 📈 **Next Steps**

- **Data Analysis**: With the data stored in your dataset, you can now **analyze** it, spot trends, or **create charts** to visualize market movements.
- **Further Customization**: Adjust your **timeframe**, **data limits**, or **symbols** to tailor the data to your needs.

---

## 🎉 **Conclusion**

This actor makes it simple to fetch **cryptocurrency market data** from **KuCoin**. Whether you're looking to scrape data for a specific pair or get data for all available coins, just set your inputs, run the actor, and you'll have all the data you need stored and ready for use in no time!

---