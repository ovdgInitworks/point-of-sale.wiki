# Q1 - Create Vite application
Create a simple React web application in this project directory using Vite react-ts template. This application is a cash registry system where a user can select certain products that already exist in the system (you can create placeholder items for now). The user should be able to enter the amount for a certain product, and then submit the item(s) to the shopping cart. The system should show the current total amount in euros for all selected items. It should also be possible to have a VAT percentage on certain items. Also, a user should be able to remove selected items from the shopping cart.

# A1 - Create Vite application
Sure, here's a proposed directory structure for a React web application using Vite for a cash register system.

### Key Features Implemented:
1. **Product Selection**: Users can select products from a dropdown list.
2. **Quantity Input**: Users can specify the quantity of the selected product.
3. **Add to Cart**: Adds the selected product and quantity to the shopping cart.
4. **Remove from Cart**: Allows users to remove items from the shopping cart.
5. **VAT Calculation**: Calculates the total amount including VAT for each product.
6. **Total Amount**: Displays the total amount in euros for all items in the cart.

# Q2 - Visual improvement
Can you make it look nice?

# A2 - Visual improvement
To make the application visually appealing, I'll add some basic styling to the App.css file and update the JSX structure in App.tsx for better layout and readability.

### Changes Made:
1. **Styling**: Added CSS for layout, colors, and spacing.
2. **Structure**: Organized the JSX into sections for better readability.
3. **Responsive Design**: Ensured the layout looks clean and user-friendly.

# Q3 - Using buttons
Could you create buttons for each individual product for the user to click on instead of a dropdown list? Also instead of the amount input field, could you create an interface that resembles a calculator, where the user can press a button to specify the amount?

# A3 - Using buttons
To implement the requested changes, I'll replace the dropdown list with individual buttons for each product and create a calculator-like interface for specifying the quantity. Here's the updated code.

### Changes Made:
1. **Product Buttons**: Replaced the dropdown with individual buttons for each product.
2. **Calculator Interface**: Added a calculator-like interface for specifying the quantity.
3. **Styling**: Updated CSS for better layout and visual appeal.

# Q4 - Usability selected product
Could you make it clearer for the user which product they have currently selected? Right now the button loses focus when selecting the amount, which is confusing for the user.

# A4 - Usability selected product
To make it clearer for the user which product is currently selected, I will add a visual indicator to the selected product button that persists even when the user interacts with the calculator. This can be achieved by applying a CSS class to the selected product button and ensuring the state is maintained.

### Changes Made:
1. **Persistent Selection**: The selected product button remains visually highlighted using the selected CSS class.
2. **Selected Product Info**: Added a text display below the product buttons to show the currently selected product details.
3. **Styling**: Improved the visual clarity of the selected product and added bold text for better emphasis.

# Q5 - Add backspace button for quantity
Next to the "clear" button for specifying the quantity, could you also add a button for removing the last entered digit? This way the user can erase one digit instead of clearing all. Please place the button of the left side of the "clear" button.

# A5 - Add backspace button for quantity
Here's the updated code to add a "Remove Last Digit" button next to the "Clear" button in the calculator section.

### Changes Made:
1. **Added "Remove Last Digit" Button**: This button removes the last digit from the quantity.
1. **Positioning**: The "Remove Last Digit" button is placed to the left of the "Clear" button.