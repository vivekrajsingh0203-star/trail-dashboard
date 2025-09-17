# HSC Bhavya Lite Dashboard

Interactive dashboard for comparing HSC (Health Service Center) performance between July and August 2025.

## Features

- **Performance Summary Cards**: Overview of key metrics with month-over-month changes
- **Interactive Table**: Detailed block-wise comparison with sorting, filtering, and search
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Real-time Filtering**: Filter by positive/negative changes
- **Search Functionality**: Find specific blocks quickly
- **Visual Indicators**: Color-coded positive/negative changes

## Metrics Tracked

1. **Active HSC**: Number of active health service centers
2. **Patients Registered**: Total patients registered in the system
3. **Online Prescribed**: Medications prescribed through online channels
4. **Provisional Diagnosis**: Preliminary diagnoses provided
5. **Vital Taken**: Vital signs measurements recorded

## Usage

1. Clone this repository
2. Open `index.html` in your web browser
3. Use the search, filter, and sort controls to explore the data
4. Hover over metric names for tooltips with explanations

## GitHub Pages Deployment

To host this dashboard on GitHub Pages:

1. Fork or clone this repository
2. Go to repository Settings
3. Navigate to Pages section
4. Select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Your dashboard will be available at `https://yourusername.github.io/repository-name`

## Data Structure

The dashboard uses JavaScript objects to store the comparison data. To update with new data:

1. Edit the `data` object in `app.js`
2. Follow the existing structure for consistency
3. The dashboard will automatically update

## Browser Compatibility

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## Contributing

Feel free to submit issues and enhancement requests!
