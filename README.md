# Theater MuleSoft API

## Project Description

Theater MuleSoft is a comprehensive RESTful API integration solution built on MuleSoft Anypoint Platform for managing complete theater operations. The system handles performances, ticket sales, actors, writers, repertoire scheduling, and integrates with external ERP systems for automated ticket processing.

## Key Features

- **Complete CRUD Operations**: Full Create, Read, Update, Delete operations for all theater entities
- **RESTful API Architecture**: Well-structured REST endpoints following best practices
- **Database Integration**: PostgreSQL database connectivity with transaction management
- **Automated File Processing**: Automatic export of ticket data to external systems
- **ERP Integration**: Dual integration with Chinese ERP (JSON) and Internal ERP (XML)
- **Business Logic**: Dynamic pricing rules based on ticket type and seat location
- **Data Validation**: Comprehensive input validation and error handling
- **File Storage**: JSON file storage for audience members with query functionality

## Technologies

- **Platform**: MuleSoft Anypoint Platform
- **Runtime**: Mule Runtime Engine 4.x
- **Design Tool**: Anypoint Studio
- **Database**: PostgreSQL
- **API Specification**: RAML (RESTful API Modeling Language)
- **Data Transformation**: DataWeave 2.0
- **Protocols**: HTTP/HTTPS, REST
- **Data Formats**: JSON, XML

## Database Schema

The system manages the following entities:

- **Gledalac** (Audience): Audience member information with ticket usage tracking
- **Glumac** (Actor): Actor details and performance assignments
- **Karta** (Ticket): Ticket management with pricing and discounts
- **Korisnik** (User): System user management
- **Pisac** (Writer): Writer/playwright information
- **Predstava** (Performance): Performance scheduling and details
- **Repertoar** (Repertoire): Theater repertoire management
- **Sala** (Hall): Theater hall and seating capacity
- **TipKarte** (Ticket Type): Ticket type definitions
- **UmjetnickoDjelo** (Artwork): Theatrical works and plays

## API Endpoints

### Audience Management (Gledalac)
- `GET /api/gledalac` - Get all audience members (supports filtering by ticket usage)
- `GET /api/gledalac/{gledalacID}` - Get audience member by ID (also exports to JSON file)
- `POST /api/gledalac` - Create new audience member
- `PUT /api/gledalac/{gledalacID}` - Update audience member
- `DELETE /api/gledalac/{gledalacID}` - Delete audience member

### Performance Management (Predstava)
- `GET /api/predstava` - Get all performances
- `GET /api/predstava/{predstavaID}` - Get performance by ID
- `POST /api/predstava` - Create new performance
- `PUT /api/predstava/{predstavaID}` - Update performance
- `DELETE /api/predstava/{predstavaID}` - Delete performance

### Ticket Management (Karta)
- `GET /api/karta` - Get all tickets
- `GET /api/karta/{kartaID}` - Get ticket by ID
- `POST /api/karta` - Create new ticket
- `PUT /api/karta/{kartaID}` - Update ticket
- `DELETE /api/karta/{kartaID}` - Delete ticket

### Actor Management (Glumac)
- `GET /api/glumac` - Get all actors
- `GET /api/glumac/{glumacID}` - Get actor by ID
- `POST /api/glumac` - Create new actor
- `PUT /api/glumac/{glumacID}` - Update actor
- `DELETE /api/glumac/{glumacID}` - Delete actor

### Writer Management (Pisac)
- `GET /api/pisac` - Get all writers
- `GET /api/pisac/{pisacID}` - Get writer by ID
- `POST /api/pisac` - Create new writer
- `PUT /api/pisac/{pisacID}` - Update writer
- `DELETE /api/pisac/{pisacID}` - Delete writer

### Artwork Management (UmjetnickoDjelo)
- `GET /api/umjetnickoDjelo` - Get all artworks
- `GET /api/umjetnickoDjelo/{umjetnickoDjeloID}` - Get artwork by ID
- `POST /api/umjetnickoDjelo` - Create new artwork
- `PUT /api/umjetnickoDjelo/{umjetnickoDjeloID}` - Update artwork
- `DELETE /api/umjetnickoDjelo/{umjetnickoDjeloID}` - Delete artwork

### Repertoire Management (Repertoar)
- `GET /api/repertoar` - Get all repertoires
- `GET /api/repertoar/{repertoarID}` - Get repertoire by ID
- `POST /api/repertoar` - Create new repertoire
- `PUT /api/repertoar/{repertoarID}` - Update repertoire
- `DELETE /api/repertoar/{repertoarID}` - Delete repertoire

### Hall Management (Sala)
- `GET /api/sala` - Get all halls
- `GET /api/sala/{salaID}` - Get hall by ID
- `POST /api/sala` - Create new hall
- `PUT /api/sala/{salaID}` - Update hall
- `DELETE /api/sala/{salaID}` - Delete hall

### Ticket Type Management (TipKarte)
- `GET /api/tipKarte` - Get all ticket types
- `GET /api/tipKarte/{tipKarteID}` - Get ticket type by ID
- `POST /api/tipKarte` - Create new ticket type
- `PUT /api/tipKarte/{tipKarteID}` - Update ticket type
- `DELETE /api/tipKarte/{tipKarteID}` - Delete ticket type

### User Management (Korisnik)
- `GET /api/korisnik` - Get all users
- `GET /api/korisnik/{korisnikID}` - Get user by ID
- `POST /api/korisnik` - Create new user
- `PUT /api/korisnik/{korisnikID}` - Update user
- `DELETE /api/korisnik/{korisnikID}` - Delete user

## Special Features

### Automated Ticket Processing
The system includes a database listener that automatically processes new tickets:
- Monitors the Karta table for new entries
- Applies business rules for premium seating
- Exports tickets to external ERP systems

### Dynamic Pricing Logic
- Balcony seats with price >= 900 get doubled price for Chinese ERP export
- Standard pricing maintained for internal ERP
- Automatic price calculation and updates

### File Integration
- **Chinese ERP**: JSON format export to `chineseERP` directory
- **Internal ERP**: XML format export to `internalERP` directory
- **Audience Data**: JSON storage in `Gledalac` directory with incremental updates

## Installation

### Prerequisites

- Anypoint Studio 7.x or newer
- Mule Runtime 4.x
- Java JDK 8 or 11
- PostgreSQL database
- Maven 3.x

### Configuration

1. Clone the repository:

2. Import into Anypoint Studio:
   - File > Import > Anypoint Studio > Packaged mule application

3. Configure database connection in the Database Config:

4. Configure file paths in File Config components:
   - Gledalac directory path
   - Chinese ERP directory path
   - Internal ERP directory path

5. Run the application

6. API Console available at: `http://localhost:8081/console`

7. API endpoints accessible at: `http://localhost:8081/api/*`

## Error Handling

The API includes comprehensive error handling for:

- **400 Bad Request**: Invalid input data or malformed requests
- **404 Not Found**: Resource does not exist
- **405 Method Not Allowed**: HTTP method not supported
- **406 Not Acceptable**: Media type not acceptable
- **409 Conflict**: Foreign key constraint violations
- **415 Unsupported Media Type**: Invalid content type
- **500 Internal Server Error**: Database connectivity issues
- **501 Not Implemented**: Endpoint not yet implemented

## Data Validation

- Null checks for required fields
- Foreign key validation
- Unique constraint validation
- Data type validation
- Business rule validation

## Query Parameters

### Audience Filtering
The GET `/api/gledalac` endpoint supports filtering:
- Header: `kartaIskoriscena` with values: `true`, `false`, or null (returns all)

## Testing

### API Console
Access the built-in API console at `http://localhost:8081/console` to:
- Browse all available endpoints
- Test requests with sample data
- View response schemas
- Validate API specifications

### Sample Requests

Create a new performance:
```json
POST /api/predstava
{
  "vrijemePocetka": "2024-12-01T19:00:00",
  "umjetnickoDjeloID": 1,
  "repertoarID": 1,
  "salaID": 1
}
```

Create a new ticket:
```json
POST /api/karta
{
  "brKarte": 101,
  "cijenaKarte": 1000,
  "iznosPopusta": 0,
  "predstavaID": 1,
  "gledalacID": 1,
  "tipKarteID": 1,
  "tipSjedista": "balkon"
}
```

## Business Logic Highlights

1. **Foreign Key Integrity**: All relationships validated before insert/update
2. **Cascade Delete Protection**: Prevents deletion of records referenced by foreign keys
3. **Automated File Generation**: Ticket data automatically exported on creation
4. **Dynamic Pricing**: Premium seat pricing rules applied automatically
5. **Incremental File Updates**: Audience data appended to existing JSON file

## Future Enhancements

- Authentication and authorization (OAuth 2.0)
- Rate limiting and throttling
- API versioning
- Advanced reporting endpoints
- Real-time notifications
- Payment gateway integration
- Email notification service
- Mobile app API support
