**Objective**

Introduce an application for managing hotel reservations and stays. Features will include tracking room availability, booking management, guest check-in and check-out.

**Scope**

API

**User Personas**

Guest
Front Desk Staff
Housekeeping


**Functional Requirements**

* Front Desk Staff
  * View all hotel room details
    * Occupants
    * Room type
    * Room Number
    * Occupied status
    * Readiness status
    * Reservations
   * Register guest in system
   * Make reservation
   * Check in guest
   * Check out guest
   * View guest list
   * View guest details
     * Room
* Housekeeping
   * See rooms that need to be readied
    * Prioritize by reservations
   * Mark room cleaned
* Guest
   * Make reservation
   * Check out from stay

**ERD**

![Screen Shot 2023-07-13 at 9 01 23 PM](https://github.com/terrence-newton/hotel-reservation-management/assets/132223028/2aebc69a-e71b-4a26-8027-8acc011d9b12)

**Entities**
* Room
  * ID
  * Status
    * Occupied
    * Dirty
    * Ready
  * Type
    * FK: Room Type
  * Floor
  * Room Number
* Room Type
  * ID
  * Name
  * Beds
  * Suite
  * Balcony
  * Direction
    * N,S,E,W
* Person
  * ID
  * Email
  * First Name
  * Last Name
* Booking
  * ID
  * FK: Person.ID
  * FK: Room.ID
  * Occupant Count
  * Start Date
  * End Date
  * Status
    * Reserved
    * Checked In
    * Checked Out
    * Canceled
* Booking Transaction
  * ID
  * Booking ID
  * Date/Time
  * Amount
  * Description

**APIs**
* Room
  * Rooms list
    GET api/v1/rooms
  * Rooms list by status
    GET api/v1/rooms?status=
  * Room details
    GET api/v1/rooms/{roomId}
  * Mark room as clean
    PUT api/v1/rooms/{roomID}/clean
* Guest
  * Guests list
    GET api/v1/guests
  * Guest details (including guest bookings)
    GET api/v1/guestId
  * Add guest
    POST api/v1/guests
* Bookings
  * Checked in bookings list
    GET api/v1/bookings/checked-in
  * Reserved bookings list
    GET api/v1/bookings/reserved
  * Booking details
    GET api/v1/bookings/{bookingId}
  * Create booking
    POST api/v1/bookings
  * Update booking
    PUT api/v1/bookings/{bookingId}
  * Add booking transaction
    POST api/v1/bookings