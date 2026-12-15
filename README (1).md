# Airbnb Dashboard – Power BI

## Project Overview
This project is an interactive Airbnb dashboard created in **Microsoft Power BI**. It presents a high-level view of Airbnb listings, reviews, hosts, pricing, availability, and room types. Users can explore the report using the available slicers.

## Dashboard KPIs
The dashboard includes five key performance indicators (KPIs):

- **Total Listings** – total number of Airbnb listings represented in the report.
- **Total Reviews** – total reviews represented in the report.
- **Total Hosts** – total hosts represented in the report.
- **Median Price** – median listing price.
- **Average Availability** – average availability across listings.

## Visualizations
The report contains the following visuals:

1. **Room Type Distribution** – donut chart showing the distribution of listings by room type.
2. **Price by Room Type** – column chart comparing price across room types.
3. **Average Availability by Room Type** – bar chart comparing average availability for each room type.
4. **Reviews by Room Type** – column chart comparing reviews across room types.

## Interactive Filters
The dashboard includes slicers for:
- Room Type
- Price
- Neighbourhood Group

These filters allow users to focus on selected listing categories, price values, and neighbourhood groups.

## Tools Used
- Microsoft Power BI Desktop
- Power Query / Power BI data model (for the report's data preparation and modelling, where applicable)

## Repository Contents
```text
Airbnb-Power-BI-Dashboard/
├── README.md
├── AIRBNB DASHBOARD.pbix
├── dashboard-screenshot.png   # Optional: add an exported screenshot of your dashboard
└── .gitignore
```

## How to View the Dashboard
1. Download the `AIRBNB DASHBOARD.pbix` file from this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open Power BI Desktop.
4. Select **File → Open**, then choose the downloaded `.pbix` file.
5. Use the slicers to interact with the dashboard.

## Dataset
The dashboard uses an Airbnb dataset. Add the original dataset's name, source link, and relevant date/region details here before publishing if you are permitted to share them. The PBIX file contains the report and its embedded model data; this repository does not currently include a separate source dataset.

## Notes
- KPI values and chart results depend on the data included in the PBIX file and the current filter selections.
- If you update the source data or file paths, refresh the report in Power BI Desktop and verify that all visuals work before committing the updated PBIX.
- Do not upload private, licensed, or personally identifying source data unless you have permission to share it.

## Author
**[Your Name]**

Add your LinkedIn profile or portfolio link here if you want to connect this project to your professional profile.
