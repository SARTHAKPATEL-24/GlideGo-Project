# GLIDE-Go – Multi-City Two-Wheeler Rental, Buying, Selling & Repair Platform

GLIDE-Go is a multi-city mobility and vehicle-services platform designed to make two-wheeler renting, buying, selling, and repairing easier, safer, and convenient. It brings vehicle owners, customers, service providers, and repair shops together in one digital marketplace. The project addresses real-world problems such as difficulty finding trusted rental vehicles, limited access to second-hand two-wheelers, scattered repair services, unclear pricing, time-consuming communication, and the lack of a platform for managing these activities.

The platform supports three main user roles: **Customer, Service Provider, and Repair Shop.**

### 1. Customer Module
Customers can create an account, log in, manage their profiles, and select their city. From the home page, they can choose between renting a vehicle, buying a used vehicle, or finding repair services. The rental section allows users to browse two-wheelers, view vehicle details, compare prices, check availability, and submit rental requests. The buy section displays second-hand vehicles with information such as model, images, condition, price, and seller details, helping customers explore options before contacting or requesting a purchase. The repair section helps users discover repair shops based on their city and required services. Customers can view shop profiles, offered services, and prices, then submit repair requests. They can also track rental, purchase, and repair activities through order and request history, and access contact and about information.

### 2. Service Provider Module
Vehicle owners and service providers can register, access a dashboard, and manage their vehicle listings. They can add vehicles for rent or sale by providing details, descriptions, prices, and images. Providers can view incoming customer requests, review request information, accept or reject requests, and manage listings and orders. The dashboard gives providers a central place to monitor vehicle-related activities, respond to customers, and maintain profiles.

### 3. Repair Shop Module
Repair shops can register by submitting shop information, profile images, available repair services, and service prices. Each shop can manage its profile and service offerings, receive repair requests, review request details, and manage repair orders. This module helps local garages improve their online visibility and connect with customers who need maintenance or repair support.

### 4. City-Based Platform and Core Functionality
GLIDE-Go is planned for multiple cities, including Ahmedabad, Gandhinagar, Vadodara, and Surat. City-based filtering helps users find relevant vehicles and repair shops instead of browsing unrelated listings. The platform is designed to support a growing marketplace, with structured vehicle and repair-shop listings for each city. Authentication, protected routes, role-based access, profile management, listing management, request handling, and order-history features help organize the experience for each user type.

### 5. Technology and Real-World Impact
The application uses a React.js frontend with Material UI for a responsive interface, and Firebase services for authentication, data storage, and image/file storage in its current implementation. Its modular structure supports future expansion, including additional cities, services, payment integration, notifications, verification, reviews, and advanced search.

Overall, GLIDE-Go aims to simplify two-wheeler mobility by connecting customers with vehicle providers and repair businesses through one accessible platform. It can reduce search effort, improve service discovery, help providers reach more customers, and make rental, resale, and repair workflows easier to manage.



# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript and enable type-aware lint rules. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
