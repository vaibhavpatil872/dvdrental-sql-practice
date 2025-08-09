

---

dvdrental SQL Practice Questions & Answers

 Easy Questions
1. List all film titles

SELECT title 
FROM film;


---

2. List all films in the "Comedy" category

SELECT f.title
FROM film f
JOIN film_category fc ON f.film_id = fc.film_id
JOIN category c ON fc.category_id = c.category_id
WHERE c.name = 'Comedy';


---

3. Display all customers' first and last names

SELECT first_name, last_name 
FROM customer;


---

4. List films longer than 100 minutes

SELECT title, length
FROM film
WHERE length > 100;


---

5. Find the most recent rental date

SELECT MAX(rental_date) AS last_rental
FROM rental;


---

6. Show the top 5 longest films

SELECT title, length
FROM film
ORDER BY length DESC
LIMIT 5;


---

7. Customers whose emails end with "@gmail.com"

SELECT first_name, last_name, email
FROM customer
WHERE email LIKE '%@gmail.com';


---

8. Total number of films

SELECT COUNT(*) AS total_films
FROM film;


---

9. List all countries alphabetically

SELECT country
FROM country
ORDER BY country ASC;


---

10. Number of films in the "Action" category

SELECT COUNT(*) AS action_films
FROM film f
JOIN film_category fc ON f.film_id = fc.film_id
JOIN category c ON fc.category_id = c.category_id
WHERE c.name = 'Action';


---

 Medium Questions

1. Number of films in each category

SELECT c.name AS category_name, COUNT(*) AS film_count
FROM category c
JOIN film_category fc ON c.category_id = fc.category_id
GROUP BY c.name
ORDER BY film_count DESC;


---

2. Total rentals for each customer

SELECT customer_id, COUNT(*) AS total_rentals
FROM rental
GROUP BY customer_id
ORDER BY total_rentals DESC;


---

3. Customer with the highest number of rentals

SELECT customer_id, COUNT(*) AS total_rentals
FROM rental
GROUP BY customer_id
ORDER BY total_rentals DESC
LIMIT 1;


---

4. Number of films each actor has appeared in

SELECT a.first_name, a.last_name, COUNT(*) AS films_count
FROM actor a
JOIN film_actor fa ON a.actor_id = fa.actor_id
GROUP BY a.first_name, a.last_name
ORDER BY films_count DESC;


---

5. Total amount of all payments

SELECT SUM(amount) AS total_payment
FROM payment;


---

6. Customers with more than 200 rentals

SELECT customer_id, COUNT(*) AS total_rentals
FROM rental
GROUP BY customer_id
HAVING COUNT(*) > 200;


---

7. Staff members and total payments they processed

SELECT s.first_name, s.last_name, SUM(p.amount) AS total_payments
FROM staff s
JOIN payment p ON s.staff_id = p.staff_id
GROUP BY s.first_name, s.last_name;


---

8. Number of rentals in 2006

SELECT COUNT(*) AS rentals_2006
FROM rental
WHERE EXTRACT(YEAR FROM rental_date) = 2006;


---

9. Rentals per month

SELECT EXTRACT(MONTH FROM rental_date) AS month, COUNT(*) AS rental_count
FROM rental
GROUP BY month
ORDER BY month;


---

10. Number of customers per store

SELECT store_id, COUNT(*) AS total_customers
FROM customer
GROUP BY store_id;


---

 Advanced (Tricky) Questions

1. Film with the highest number of rentals

SELECT f.title, COUNT(*) AS rental_count
FROM film f
JOIN inventory i ON f.film_id = i.film_id
JOIN rental r ON i.inventory_id = r.inventory_id
GROUP BY f.title
ORDER BY rental_count DESC
LIMIT 1;


---

2. Top 5 customers by total spending

SELECT c.first_name, c.last_name, SUM(p.amount) AS total_spent
FROM customer c
JOIN payment p ON c.customer_id = p.customer_id
GROUP BY c.first_name, c.last_name
ORDER BY total_spent DESC
LIMIT 5;


---

3. Most recent rental date for each customer

SELECT customer_id, MAX(rental_date) AS last_rental
FROM rental
GROUP BY customer_id;


---

4. Average film length for each actor

SELECT a.first_name, a.last_name, AVG(f.length) AS avg_length
FROM actor a
JOIN film_actor fa ON a.actor_id = fa.actor_id
JOIN film f ON fa.film_id = f.film_id
GROUP BY a.first_name, a.last_name
ORDER BY avg_length DESC;


---

5. Day of the week for rentals

SELECT TO_CHAR(rental_date, 'Day') AS rental_day, COUNT(*) AS rentals_count
FROM rental
GROUP BY rental_day;


---

6. Rank top 3 films by rental count

SELECT title, rental_count, rank
FROM (
    SELECT f.title, COUNT(*) AS rental_count,
           RANK() OVER (ORDER BY COUNT(*) DESC) AS rank
    FROM film f
    JOIN inventory i ON f.film_id = i.film_id
    JOIN rental r ON i.inventory_id = r.inventory_id
    GROUP BY f.title
) sub
WHERE rank <= 3;


---

7. First rental date for each customer

SELECT customer_id, rental_date
FROM (
    SELECT customer_id, rental_date,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY rental_date) AS rn
    FROM rental
) sub
WHERE rn = 1;


---

8. Category with the most films

SELECT c.name, COUNT(*) AS film_count
FROM category c
JOIN film_category fc ON c.category_id = fc.category_id
GROUP BY c.name
ORDER BY film_count DESC
LIMIT 1;


---

9. Total payment amount per store

SELECT s.store_id, SUM(p.amount) AS total_amount
FROM store s
JOIN staff st ON s.store_id = st.store_id
JOIN payment p ON st.staff_id = p.staff_id
GROUP BY s.store_id;


---

10. Number of unique customers renting each year

SELECT EXTRACT(YEAR FROM rental_date) AS year, COUNT(DISTINCT customer_id) AS unique_customers
FROM rental
GROUP BY year
ORDER BY year;


---


