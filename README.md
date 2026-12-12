# FoodBridge AI

A small web app that predicts how much surplus food a canteen, hostel mess or restaurant will have, and finds the best nearby NGO to collect it before it spoils.

Built for the AI Capstone Project (UN SDG 12: Responsible Consumption and Production).

## What it does

- **Forecast**: fits a straight-line trend plus a day-of-week correction on past daily surplus and predicts the next 7 days. It also suggests how much less to cook.
- **Matching**: ranks receivers by distance, capacity and whether pickup is possible before the food expires.
- **Impact**: tracks kg of food redirected, meals served and CO2 avoided.

## Run it

No install needed. Open `index.html` in any browser.

## Host it free (GitHub Pages)

1. Upload `index.html` and `README.md` to a new public GitHub repository.
2. Settings > Pages > Source: Deploy from a branch > `main` / root > Save.
3. Your live link will be `https://<username>.github.io/<repo-name>/`.

## Notes

Receivers and past surplus numbers are sample data. In a real deployment they would come from a database and a live NGO directory.
