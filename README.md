# Flight Fare Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811) ![300k flights](https://img.shields.io/badge/300k%20flights-257de0) ![MIT License](https://img.shields.io/badge/MIT%20License-green)

What makes a flight in India cheap or expensive? This **Power BI** dashboard explores **300,257 flights** between big Indian cities.

![The Power BI dashboard](https://github.com/user-attachments/assets/32e223bc-1fb0-4454-87cf-11fa4d57e4b8)

## What the data says

**Non-stop is cheapest.** You might expect to pay more to avoid a stop, but here it is the other way round.

![Median fare by number of stops](images/fares-by-stops.png)

**The airline matters too.** The typical economy fare on Vistara is about twice the one on AirAsia.

![Median economy fare by airline](images/fares-by-airline.png)

**Business class costs about nine times more.** The typical fare is ₹53,164, against ₹5,772 in economy.

<details>
<summary><b>What is in the data?</b></summary>

<br>

- **Flight:** airline, route, class, stops, duration
- **Time:** day, month, departure and arrival hour
- **Extra:** season, weather, seats left, plane capacity, a competitor's price

It covers flights in February and March, 8 airlines and 30 routes. It comes from [this Kaggle dataset](https://www.kaggle.com/datasets/chidinmaokonta/flight-price-prediction-dataset-freshly-cleaned).

These charts show what goes together with a higher fare. They don't prove what causes it.

</details>

## Open it

1. Download `Flight Ticket Dashboard.pbix`
2. Open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), which is free

| File | What it is |
|---|---|
| `Flight Ticket Dashboard.pbix` | The dashboard |
| `Flight_Data.xlsb` | The data |
| `Fare pricing prediction ppt.pptx` | The slides |

## License

MIT. See [LICENSE](LICENSE). The data belongs to its [Kaggle source](https://www.kaggle.com/datasets/chidinmaokonta/flight-price-prediction-dataset-freshly-cleaned).

---

<p align="center">
  👨‍💻 <b>Prepared by Deepak Prajapati</b><br>
  <a href="https://deepak420-grandmaster.github.io/Deepak_Prajapati_portfolio.github.io/">Portfolio</a> · <a href="https://www.linkedin.com/in/deepak-prajapati-695963204">LinkedIn</a> · <a href="https://github.com/Deepak420-GrandMaster">GitHub</a>
</p>
