# DealConnect — Rental Property Listings App

> A Flutter app where dealers list rental properties, admins approve them, and customers browse and save them. Built on Firebase.
> **This is a project showcase. The source code lives in a private repository.**

**Live demo:** https://mansiisharmaa.github.io/dealconnect-demo/

## Sign in

The live demo runs in the browser on fictional sample listings. Use one of these demo accounts. The password is the same for all four: `Demo-2c648df9`

| Role | Email | What you can do |
| --- | --- | --- |
| Customer | `riya.customer@example.com` | Browse, search and filter listings, and save favorites |
| Customer | `karan.customer@example.com` | The same, with a different set of favorites |
| Dealer | `aman.dealer@example.com` | See your own listings and add new ones, which wait for admin approval |
| Dealer | `simran.dealer@example.com` | The same, with a different set of listings |

---

## Screenshots

| Sign-in and customer dashboard | Sign-in | Customer dashboard |
| --- | --- | --- |
| <img src="screenshots/preview.gif" alt="DealConnect sign-in and customer dashboard, animated" width="260"> | <img src="screenshots/sign-in.jpg" alt="DealConnect sign-in screen" width="260"> | <img src="screenshots/customer-dashboard.jpg" alt="DealConnect customer dashboard with property listings" width="260"> |

Captured from the Flutter web build at a phone-sized viewport. The listings shown are fictional demo data.

## What it does

- **Three roles.** Customers browse listings. Dealers add and manage their own listings. Admins approve listings and manage users.
- **Approval queue.** Every listing a dealer adds or edits waits as pending until an admin approves or rejects it. Customers see approved listings only.
- **Search and filters.** Search by city, locality or title, then narrow by property type, monthly rent range, bedrooms and furnishing.
- **Favorites.** Customers save listings with one tap and find them on a separate Saved screen.
- **Listing details.** Rent, area, bedrooms, furnishing, description and the contact person, with one-tap copy of the phone number.
- **User management.** Admins can change a user's role, suspend or restore an account, and add a second admin. The app allows two admins at most.
- **Live updates.** Screens listen to Firestore, so a new approval or a changed listing shows up without a refresh.
- **Stays signed in.** The app restores the saved session on launch and opens the right dashboard for the role.

## How it works

```text
 Customer                 Dealer                     Admin
 browse · search ·        add / edit listings        approve / reject listings
 filter · save            (always saved as pending)  manage users and roles
     │                        │                          │
     └──────────────┬─────────┴──────────────────────────┘
                    │
        Flutter app (Android · iOS · web)
                    │
     ┌──────────────┴───────────────┐
     │ Firebase Authentication      │  email and password sign-in
     │ Cloud Firestore              │  users · properties · favorites
     │ Firestore security rules     │  enforce roles on the server
     └──────────────────────────────┘
```

A user document holds the role (`customer`, `dealer` or `admin`) and a blocked flag. A property document holds the listing and its status (`pending`, `approved` or `rejected`). Favorites live in a sub-collection under each user.

## Security

The project ships a Firestore rules file that puts these checks on the server, not just in the screens:

- **Roles are protected.** A user cannot change their own role or unblock themselves.
- **No admin sign-up.** People register as a customer or dealer. Admin accounts are created only by an existing admin.
- **Dealers cannot self-approve.** The rules accept a dealer's listing only with the status `pending`.
- **Private data stays private.** Only admins can read the user list. Everyone else reads only their own profile and favorites.
- **Suspended accounts are signed out** at login and when a saved session is restored.

## Stack

`Flutter` · `Dart` · `Firebase Authentication` · `Cloud Firestore` · `Material 3`

## Related

- [Portfolio](https://mansiisharmaa.github.io/myportfolio/#dealconnect) · [GitHub profile](https://github.com/mansiisharmaa)
