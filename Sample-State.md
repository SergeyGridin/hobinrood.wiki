# Sample State
```
{
  entities: {
    stocks: {
      1: {
        id: 1,
        name: "Apple",
        ticket: "AAPL",
        price: 198.00,
        high: 199.37,
        low: 197.15,
        marketCap: 937,000,000,000
        peRatio: 16.29
      },
      2: {
        id: 2,
        name: "Delta Air Lines",
        ticket: "DAL",
        price: 58.05,
        dayHigh: 59.84,
        dayLow: 57.55,
        marketCap: 38,200,000,000,
        peRatio: 9,69
      },
      3: {
        id: 3,
        name: "Amazon",
        ticket: "AMZN",
        price: 1843.06,
        dayHigh: 1851.06,
        dayLow: 1841.30,
        marketCap: 900,380,000,000,
        peRatio: 92.93
      },
    },
    users: {
      1: {
        id: 1,
        username: "someguy"
      },
      2: {
        id: 2,
        username: "anotherguy"
      }
    },
    transactions: {
      1: {
        id: 1,
        stockId: 1,
        userId: 1,
        price: 198.00
        num_shares: 100
      },
      2: {
        id: 2,
        stockId: 3,
        userId: 1,
        price: 58.05,
        num_shares: 100
      },
      3: {
        id: 3,
        stockId: 2,
        userId: 2,
        price: 1851.12,
        num_shares: 100
      }
    },
    watchlists: {
      1: {
        id: 1,
        userId: 1,
        stockId: [1,2]
      },
      2: {
        id: 2,
        userId: 2,
        stockId: [3]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    tradeForm: ["Not enough buying power"],
  },
  session: { currentUserId: 1 }
}