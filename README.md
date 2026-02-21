# Product Filtering and Sorting Application

This is a Next.js application built with TypeScript and Shadcn UI that demonstrates reusable components, product filtering, and dynamic sorting.


## Code Explanation

### 1. types/index.ts

This file defines TypeScript types used throughout the application.

SelectOption  
Represents an option inside a select dropdown.

Properties:
- value: string — The internal value of the option  
- label: string — The display text shown to users  


### 2. components/select-control.tsx

A reusable select dropdown component built using Shadcn UI.

Purpose  
Provides a customizable select dropdown with label and grouped options.

Props:
- selectLabel: Text label displayed before the select  
- value: Currently selected value (controlled component)  
- onValueChange: Callback function triggered when selection changes  
- options: Array of SelectOption objects  
- groupLabel: Label for the option group  
- placeholder: Placeholder text when no value is selected  

Features:
- Uses Shadcn Select components for consistent UI  
- Styled with Tailwind CSS  
- White background with large text and custom height  
- Horizontal layout using flexbox  


### 3. components/product-card.tsx

A card component for displaying product information.

Purpose  
Renders individual product details in a structured card layout.

Props:
- name: Product name (string)  
- price: Product price (number)  
- category: Product category ("electronics" | "clothing" | string)  

Features:
- Uses Shadcn Card components  
- Displays product name as a large title  
- Formats price to two decimal places ($XX.XX)  
- Renders category as a badge:
  - "electronics" → default variant  
  - "clothing" → secondary variant  
- Styled with white background and gray border  


### 4. app/page.tsx

The main homepage that handles product filtering and sorting.

Purpose  
Displays a filterable and sortable list of products.

State Management:
- filterCategory: Controls category-based filtering  
- sortBy: Controls price sorting order  

Data:
Contains four sample products:
- Two electronics items  
- Two clothing items  

Each product includes:
- id  
- name  
- price  
- category  

Features:
- Category filter with options:
  - All Products  
  - Electronics  
  - Clothing  
- Sorting options:
  - Default  
  - Price Low to High  
  - Price High to Low  
- Dynamic filtering based on selected category  
- Dynamic sorting based on selected price order  
- Responsive grid layout:
  - 1 column on mobile  
  - 2 columns on medium screens and above  
- Clean layout with centered container and neutral background  


## Application Flow

1. User selects a category filter (default: All Products)  
2. User selects a sort option (default: Default)  
3. Products are filtered by category if a specific category is selected  
4. Filtered products are sorted by price if a sort option is selected  
5. Results are displayed using ProductCard components in a responsive grid  


## Technology Stack

Framework: Next.js (App Router with "use client")  
UI Library: Shadcn UI  
Styling: Tailwind CSS  
Language: TypeScript  
State Management: React useState hooks  


## Getting Started

Run the development server:

```
npm run dev
```

or

```
pnpm dev
```

Open the application in your browser:

http://localhost:3000


## Editing the Project

You can modify the main page by editing:

app/page.tsx

Changes will automatically reflect in the browser during development.


## Deployment

This Next.js application can be deployed using the Vercel platform or any environment that supports Node.js and Next.js.
