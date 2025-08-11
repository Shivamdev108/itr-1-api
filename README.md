# ITR-1 API

A RESTful API for managing Income Tax Return (ITR-1) data built with CodeIgniter 4.

## Overview

This API provides endpoints to manage personal information, addresses, bank details, ITR returns, and filing status for Income Tax Return (ITR-1) filings.

## What is CodeIgniter?

CodeIgniter is a PHP full-stack web framework that is light, fast, flexible and secure.
More information can be found at the [official site](https://codeigniter.com).

This repository holds a composer-installable app starter.
It has been built from the
[development repository](https://github.com/codeigniter4/CodeIgniter4).

More information about the plans for version 4 can be found in [CodeIgniter 4](https://forum.codeigniter.com/forumdisplay.php?fid=28) on the forums.

You can read the [user guide](https://codeigniter.com/user_guide/)
corresponding to the latest version of the framework.

## Installation & updates

`composer create-project codeigniter4/appstarter` then `composer update` whenever
there is a new release of the framework.

When updating, check the release notes to see if there are any changes you might need to apply
to your `app` folder. The affected files can be copied or merged from
`vendor/codeigniter4/framework/app`.

## Setup

Copy `env` to `.env` and tailor for your app, specifically the baseURL
and any database settings.

## Important Change with index.php

`index.php` is no longer in the root of the project! It has been moved inside the *public* folder,
for better security and separation of components.

This means that you should configure your web server to "point" to your project's *public* folder, and
not to the project root. A better practice would be to configure a virtual host to point there. A poor practice would be to point your web server to the project root and expect to enter *public/...*, as the rest of your logic and the
framework are exposed.

**Please** read the user guide for a better explanation of how CI4 works!

## Repository Management

We use GitHub issues, in our main repository, to track **BUGS** and to track approved **DEVELOPMENT** work packages.
We use our [forum](http://forum.codeigniter.com) to provide SUPPORT and to discuss
FEATURE REQUESTS.

This repository is a "distribution" one, built by our release preparation script.
Problems with it can be raised on our forum, or as issues in the main repository.

## Server Requirements

PHP version 8.1 or higher is required, with the following extensions installed:

- [intl](http://php.net/manual/en/intl.requirements.php)
- [mbstring](http://php.net/manual/en/mbstring.installation.php)

> [!WARNING]
> - The end of life date for PHP 7.4 was November 28, 2022.
> - The end of life date for PHP 8.0 was November 26, 2023.
> - If you are still using PHP 7.4 or 8.0, you should upgrade immediately.
> - The end of life date for PHP 8.1 will be December 31, 2025.

Additionally, make sure that the following extensions are enabled in your PHP:

- json (enabled by default - don't turn it off)
- [mysqlnd](http://php.net/manual/en/mysqlnd.install.php) if you plan to use MySQL
- [libcurl](http://php.net/manual/en/curl.requirements.php) if you plan to use the HTTP\CURLRequest library

## API Endpoints

### Personal Information

- `GET /api/personal-info` - List all personal information records
- `GET /api/personal-info/{id}` - Get personal information by ID
- `POST /api/personal-info` - Create new personal information
- `PUT /api/personal-info/{id}` - Update personal information
- `DELETE /api/personal-info/{id}` - Delete personal information
- `GET /api/personal-info/pan/{pan}` - Get personal information by PAN
- `GET /api/personal-info/{id}/address` - Get personal information with addresses
- `GET /api/personal-info/{id}/complete` - Get complete personal information with all related data

### Addresses

- `GET /api/address` - List all addresses
- `GET /api/address/{id}` - Get address by ID
- `POST /api/address` - Create new address
- `PUT /api/address/{id}` - Update address
- `DELETE /api/address/{id}` - Delete address
- `GET /api/address/personal-info/{id}` - Get addresses by personal info ID
- `GET /api/address/entity/{type}/{id}` - Get addresses by entity type and ID

### Bank Details

- `GET /api/bank-details` - List all bank details
- `GET /api/bank-details/{id}` - Get bank details by ID
- `POST /api/bank-details` - Create new bank details
- `PUT /api/bank-details/{id}` - Update bank details
- `DELETE /api/bank-details/{id}` - Delete bank details
- `GET /api/bank-details/personal-info/{id}` - Get bank details by personal info ID
- `GET /api/bank-details/personal-info/{id}/primary` - Get primary bank account for personal info ID
- `PUT /api/bank-details/{id}/set-primary` - Set bank account as primary

### ITR Returns

- `GET /api/itr-returns` - List all ITR returns
- `GET /api/itr-returns/{id}` - Get ITR return by ID
- `POST /api/itr-returns` - Create new ITR return
- `PUT /api/itr-returns/{id}` - Update ITR return
- `DELETE /api/itr-returns/{id}` - Delete ITR return
- `GET /api/itr-returns/personal-info/{id}` - Get ITR returns by personal info ID
- `GET /api/itr-returns/assessment-year/{year}` - Get ITR returns by assessment year
- `GET /api/itr-returns/status/{status}` - Get ITR returns by status
- `GET /api/itr-returns/{id}/filing-status` - Get ITR return with filing status
- `GET /api/itr-returns/{id}/complete` - Get complete ITR return with all related data
- `PUT /api/itr-returns/{id}/status` - Update ITR return status

### Filing Status

- `GET /api/filing-status` - List all filing statuses
- `GET /api/filing-status/{id}` - Get filing status by ID
- `POST /api/filing-status` - Create new filing status
- `PUT /api/filing-status/{id}` - Update filing status
- `DELETE /api/filing-status/{id}` - Delete filing status
- `GET /api/filing-status/itr-return/{id}` - Get filing status by ITR return ID
- `GET /api/filing-status/acknowledgment/{number}` - Get filing status by acknowledgment number
- `GET /api/filing-status/{id}/return-details` - Get filing status with return details
- `PUT /api/filing-status/{id}/mark-defective` - Mark filing status as defective
- `PUT /api/filing-status/{id}/clear-defective` - Clear defective status

## Data Models

### Personal Information

```json
{
  "id": 1,
  "pan": "ABCDE1234F",
  "first_name": "John",
  "middle_name": null,
  "last_name": "Doe",
  "date_of_birth": "1990-01-01",
  "gender": "MALE",
  "aadhaar_number": "123456789012",
  "father_name": "James Doe",
  "email": "john.doe@example.com",
  "mobile": "9876543210",
  "created_at": "2023-01-01 12:00:00",
  "updated_at": "2023-01-01 12:00:00"
}
```

### Address

```json
{
  "id": 1,
  "entity_type": "PERSONAL_INFO",
  "entity_id": 1,
  "address_type": "RESIDENTIAL",
  "flat_door_building": "123",
  "premises_building_village": "Main Street",
  "road_street_lane": "Downtown",
  "area_locality": "Central Area",
  "town_city_district": "Metropolis",
  "state": "Maharashtra",
  "country": "India",
  "pincode": "400001",
  "is_primary": true,
  "created_at": "2023-01-01 12:00:00",
  "updated_at": "2023-01-01 12:00:00"
}
```

### Bank Details

```json
{
  "id": 1,
  "personal_info_id": 1,
  "account_number": "1234567890",
  "account_type": "SAVINGS",
  "ifsc_code": "ABCD0001234",
  "bank_name": "Example Bank",
  "branch_name": "Main Branch",
  "is_primary": true,
  "created_at": "2023-01-01 12:00:00",
  "updated_at": "2023-01-01 12:00:00"
}
```

### ITR Return

```json
{
  "id": 1,
  "personal_info_id": 1,
  "assessment_year": "2023-24",
  "return_type": "ITR-1",
  "filing_type": "ORIGINAL",
  "status": "DRAFT",
  "created_at": "2023-01-01 12:00:00",
  "updated_at": "2023-01-01 12:00:00"
}
```

### Filing Status

```json
{
  "id": 1,
  "itr_return_id": 1,
  "filing_date": "2023-07-31",
  "acknowledgment_number": "ABCDE1234F31072023",
  "filing_mode": "ONLINE",
  "is_defective": false,
  "defective_notice_date": null,
  "defective_notice_number": null,
  "created_at": "2023-07-31 12:00:00",
  "updated_at": "2023-07-31 12:00:00"
}
```
#   i t r - 1 - a p i  
 