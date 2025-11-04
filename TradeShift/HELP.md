# TradeShift - Financial Portfolio Management Platform

## Getting Started

### Prerequisites
- Java 17
- Maven
- MySQL

### Setup
1. Create MySQL database: `tradeshift_db`
2. Update database credentials in `application.yml`
3. Run: `mvn spring-boot:run`
4. Access API at: `http://localhost:8080`

### API Endpoints
- POST `/api/auth/register` - User registration
- POST `/api/auth/login` - User login
- GET `/api/portfolio` - Get portfolio (requires JWT)