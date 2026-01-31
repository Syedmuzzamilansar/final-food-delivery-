# final-food-delivery-
Final food delivery dataset and analysis using Python
# Final Food Delivery Dataset and Analysis

## 📌 Project Overview
This project presents a complete data integration and analysis workflow for a food delivery platform.  
Multiple real-world data sources were combined into a single, analysis-ready dataset and explored using Python and Jupyter Notebook.

The project focuses on understanding:
- User behavior
- Membership impact (Gold vs Regular)
- City-wise and cuisine-wise performance
- Revenue trends and patterns

---

## 📂 Datasets Used

The final dataset was created by merging the following sources:

1. **orders.csv**  
   - Transactional order data  
   - Contains order date, order amount, user ID, and restaurant ID  

2. **users.json**  
   - User master data  
   - Contains user details such as city and membership type  

3. **restaurants.sql**  
   - Restaurant master data  
   - Contains cuisine type and restaurant ratings  

---

## 🔗 Data Integration Logic

- **Primary dataset:** Orders  
- **Join type:** LEFT JOIN (to retain all orders)

### Join Keys:
- `orders.user_id` → `users.user_id`
- `orders.restaurant_id` → `restaurants.restaurant_id`

The merged output is stored as:

