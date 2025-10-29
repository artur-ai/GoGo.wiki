Welcome to the GoGo wiki!            

Our endpoints:

# Registration
GET/api/auth/resister
POST/api/auth/register


# Catalog
GET/api/cars
GET/api/cars/{id}

# Bookings
GET/api/booking
POST/api/bookings

# Delivery
GET/api/delivery
POST/api/delivery


Our tables:

CREATE TABLE users(
id SERIAL PRIMARY KEY,
name VARCHAR(100) NOT NULL,
email VARCHAR(150) UNIQUE NOT NULL,
phone VARCHAR(15) NOT NULL,
password VARCHAR(150) NOT NULL,
passport_url VARCHAR(255) NOT NULL,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
); 

CREATE TABLE cars(
id SERIAL PRIMARY KEY,
brand VARCHAR(50) NOT NULL,
model VARCHAR(50) NOT NULL,
year INTEGER NOT NULL,
fuel_type VARCHAR(50) NOT NULL,
engine VARCHAR(50) NOT NULL,
price_per_minute DECIMAL(10, 2) NOT NULL,
price_per_hour DECIMAL(10, 2) NOT NULL,
price_per_day DECIMAL(10, 2) NOT NULL,
insurance_price DECIMAL(10, 2) DEFAULT 0,
image_url VARCHAR(255),
)

CREATE TABLE bookings(
id SERIAL PRIMARY KEY,
user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
car_id INTEGER REFERENCES cars(id) ON DELETE CASCADE,
start_date DATE NOT NULL,
time_start TIME NOT NULL,
duration VARCHAR(120)
)


CREATE TABLE deliveries (
id SERIAL PRIMARY KEY,
user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
booking_id INTEGER REFERENCES bookings(id) ON DELETE CASCADE,
car_id INTEGER REFERENCES cars(id) ON DELETE CASCADE,
phone VARCHAR(15) NOT NULL,
delivery_address VARCHAR(255) NOT NULL,
delivery_date DATE NOT NULL,
delivery_time TIME NOT NULL,
delivery_price DECIMAL(10, 2) DEFAULT 400,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)










