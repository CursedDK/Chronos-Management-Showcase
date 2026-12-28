# Chronos Management

**In development** · [Visit the app](https://app.makidk.net/) · [View screenshots](https://dimitriskgm.dev/#myProject)

I'm building a booking platform for local businesses. Customers need to find a service and choose a time. The business needs to see how that booking fits into the rest of the day.

![Chronos Management landing page with a daily schedule and booking confirmation](https://dimitriskgm.dev/api/uploads/project-images/20261206190950-602dfd08f2e148e8b0637ce4bd2ea6e3.jpg)

## Two views of the same appointment

Customers can find a business, choose a service and book an available time. They can return to see their upcoming bookings.

On the business side, the team can switch between a calendar and a list of bookings. They can set regular hours, make exceptions for specific days and choose which resources customers can book. The design challenge is keeping the times customers see in sync with those changes.

I use **Angular** for the booking interface, **ASP.NET Core** for the API and **Appwrite** for backend services.

```mermaid
flowchart TD
    C[Customer booking] --> A[Angular interface]
    B[Business schedule] --> A
    A <--> API[ASP.NET Core API]
    API <--> S[Appwrite services]
```

---

This is a public showcase. The source code is private. · [CursedDK](https://github.com/CursedDK)
