
# Golden Acres Farmers Market - Storefront

*Fresh from the farm.*

Golden Acres is a farmers market-inspired e-commerce website
developed for my Year Up United Java Application Development
Capstone 3.

The storefront connects to a Spring Boot REST API, allowing
customers to browse products, manage their shopping carts,
update their profiles, and complete orders.

The website was customized from the instructor-provided
Grocery Store frontend starter project.

## Project Repositories

- [Golden Acres Backend API](https://github.com/user-jn/golden-acres-api)
- [Golden Acres Frontend](https://github.com/user-jn/golden-acres-client)
- [GitHub Project Board](https://github.com/users/user-jn/projects/5/views/1)

## Features

- Golden Acres farmers market branding
- Custom logo and color palette
- Product catalog
- Category filtering
- Minimum and maximum price filtering
- Product subcategory filtering
- Customer registration and login
- Shopping cart management
- Shopping cart quantity updates
- Customer profile management
- Order checkout
- Our Story page

## Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML | Website structure |
| CSS | Styling and layout |
| JavaScript | Website functionality |
| Bootstrap | User interface components |
| Axios | HTTP requests to the backend |
| Mustache | Dynamic HTML templates |
| Git and GitHub | Version control |
| IntelliJ IDEA | Development environment |

## Design

Golden Acres was designed around a farmers market theme,
using forest green, harvest gold, and cream colors.

The goal was to create a welcoming storefront while preserving
the functionality of the original grocery store application.

Frontend customizations include:

- Golden Acres logo and brand identity
- Updated website title
- Improved navigation layout
- Updated product card styling
- Improved price filter labeling
- Custom Our Story page
- Checkout integration with the backend API

## Application Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Golden Acres Website]
    B --> C[JavaScript and Axios]
    C --> D[Spring Boot REST API]
    D --> E[Spring Security]
    E --> F[Application Services]
    F --> G[(MySQL Database)]
```

The frontend sends HTTP requests to the backend API.

The backend handles business logic, authentication,
authorization, and database operations.

## Project Structure

```text
golden-acres-client/
├── css/
├── images/
├── js/
├── templates/
├── index.html
└── README.md
```

| Directory | Responsibility |
| --- | --- |
| css | Website styling and layout |
| images | Product images and branding assets |
| js | Application logic and API communication |
| templates | Reusable HTML templates |
| index.html | Main application entry point |

## Getting Started

### Prerequisites

- Git
- IntelliJ IDEA or another code editor
- Web browser
- Running Golden Acres backend API
- Running MySQL database

### 1. Clone the Frontend

```bash
git clone https://github.com/user-jn/golden-acres-client.git
cd golden-acres-client
```

### 2. Configure the Backend

Follow the setup instructions in the
[Golden Acres Backend README](https://github.com/user-jn/golden-acres-api).

The backend API must be running at:

```text
http://localhost:8080
```

### 3. Verify API Configuration

Open:

```text
js/config.js
```

Verify that the configured API base URL points to:

```text
http://localhost:8080
```

### 4. Launch the Website

Open the frontend project in IntelliJ IDEA.

Open `index.html` using IntelliJ's browser integration.

Make sure the MySQL database and Spring Boot backend
are both running before using the storefront.

## Customer Shopping Experience

1. Browse the available products.
2. Filter products by category, price, or type.
3. Register or log in.
4. Add products to the shopping cart.
5. Review or update cart quantities.
6. Complete customer shipping information.
7. Submit the order.
8. Verify that the shopping cart has been cleared.

## Authentication

The storefront communicates with the backend using
JWT-based authentication.

Customers must log in before accessing protected
features such as their shopping cart, customer profile,
and checkout.

Authentication and authorization are enforced by the
backend API.

## Testing

The storefront was manually tested alongside the Spring Boot
backend and MySQL database.

Testing included:

- Product catalog loading
- Product filtering
- Customer login
- Shopping cart operations
- Customer profile updates
- Checkout
- Shopping cart clearing after checkout
- Our Story navigation

Backend functionality was also verified using JUnit,
Mockito, Insomnia, and MySQL Workbench.

## Screenshots and Documentation

Storefront screenshots and technical documentation are
maintained in the backend repository.

- [Backend Documentation](https://github.com/user-jn/golden-acres-api)
- [Project Screenshots](https://github.com/user-jn/golden-acres-api/tree/master/docs/screenshots/final)
- [Application Architecture](https://github.com/user-jn/golden-acres-api/blob/master/docs/ARCHITECTURE.md)
- [Requirements and Future Improvements](https://github.com/user-jn/golden-acres-api/blob/master/docs/REQUIREMENTS.md)

## Future Improvements

Potential improvements for future versions include:

- Individual cart item removal
- Customer order history
- Improved product searching
- Inventory availability indicators
- Payment processing

These features are outside the current capstone scope.

The current checkout functionality creates orders
without processing real payments.

## Lessons Learned

This project helped me understand how a frontend application
communicates with a REST API and how backend functionality
becomes available to customers through a user interface.

I also gained experience customizing an existing application
without unnecessarily replacing its original structure.

Keeping the frontend and backend in separate repositories
helped me organize changes and maintain a clearer
development workflow.

## Acknowledgments

The original frontend starter project was provided by
my Year Up United Java Application Development instructor.

Golden Acres builds upon that starter project through
custom branding, visual improvements, checkout integration,
testing, and documentation.

---

**Golden Acres Farmers Market**

*Fresh from the farm.*
