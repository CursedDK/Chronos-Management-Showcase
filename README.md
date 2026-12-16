# Chronos Management

**In development** · [Visit the app](https://app.makidk.net/) · [View screenshots](https://dimitriskgm.dev/#myProject)

I'm building a booking platform for local businesses. Customers need to find a service and choose a time. The business needs to see how that booking fits into the rest of the day.

![Chronos Management landing page with a daily schedule and booking confirmation](https://dimitriskgm.dev/api/uploads/project-images/20261206190950-602dfd08f2e148e8b0637ce4bd2ea6e3.jpg)

## Two views of the same appointment

The customer sees a choice of services, available times and a confirmation. The business sees a schedule of appointments. The design challenge is keeping those views consistent as the day fills up.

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
