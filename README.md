# LuxeStay

A property rental platform with a Laravel backend, a mobile app for guests, and a web admin dashboard for managing listings and bookings.

## Overview

LuxeStay handles the full rental flow — browsing properties, booking stays, and managing listings from an admin dashboard — with real-time push notifications keeping users updated on booking activity.

## Features

- **Property listings** — browse and search available properties
- **Booking system** — reserve properties and manage booking status
- **Web admin dashboard** — manage listings, bookings, and users
- **Push notifications** — real-time updates via Firebase Cloud Messaging (FCM), including device token management

## Tech Stack

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

## Architecture

- **Backend (Laravel)** — handles listings, bookings, auth, and FCM notification dispatch
- **Mobile app** — guest-facing interface for browsing and booking properties
- **Web admin dashboard** — for property and booking management

## Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/luxestay.git
cd luxestay
composer install
cp .env.example .env
php artisan key:generate
# set your DB credentials and Firebase server key in .env
php artisan migrate --seed
php artisan serve
```
