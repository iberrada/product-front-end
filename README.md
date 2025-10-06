# Angular Product Store

A modern Angular web application that displays a list of products from an API and allows users to view detailed information about each product.

## Features

- 📦 **Product List View**: Browse all available products in a beautiful grid layout
- 🔍 **Product Detail View**: Click on any product to view comprehensive details
- 🎨 **Modern UI**: Beautiful gradient background with card-based design
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- ⭐ **Product Ratings**: View star ratings and review counts
- 🏷️ **Categories**: Products organized by category
- 🖼️ **Product Images**: High-quality product images

## API

This application uses the [Fake Store API](https://fakestoreapi.com/) to fetch product data.

## Installation

1. Install dependencies:
```bash
npm install
```

## Running the Application

Start the development server:
```bash
npm start
```

Navigate to `http://localhost:4200/` in your browser. The application will automatically reload if you change any of the source files.

## Project Structure

```
src/
├── app/
│   ├── components/
│   │   ├── product-list/       # Product list component
│   │   └── product-detail/     # Product detail component
│   ├── models/
│   │   └── product.model.ts    # Product interface
│   ├── services/
│   │   └── product.service.ts  # Product API service
│   ├── app.component.ts        # Root component
│   └── app.routes.ts           # Routing configuration
├── index.html                   # Main HTML file
├── main.ts                      # Application entry point
└── styles.css                   # Global styles
```

## Technologies Used

- **Angular 17**: Latest version with standalone components
- **TypeScript**: Type-safe development
- **RxJS**: Reactive programming for API calls
- **CSS3**: Modern styling with gradients and animations
- **HttpClient**: For API communication

## How It Works

1. **Product List**: The home page displays all products fetched from the API in a grid layout
2. **Navigation**: Click on any product name to navigate to the detail view
3. **Product Details**: View comprehensive information including:
   - Product image
   - Title and description
   - Price
   - Category
   - Star rating and review count
   - Additional product information
4. **Back Navigation**: Click the "Back to Products" button to return to the list

## Build

Run `npm run build` to build the project. The build artifacts will be stored in the `dist/` directory.
