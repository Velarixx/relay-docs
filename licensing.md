# Licensing

[Documentation](README.md) › Licensing

You do not need a licence key for Lockroom Community. For Lockroom Enterprise features you do. There are two kinds:

- **A subscription** (the usual way). Customers subscribe monthly or yearly on the vendor's
  licence server, receive an activation key by email, and paste it into Lockroom. Lockroom checks
  in with the licence server every six hours.
- **An offline key**, for servers that cannot reach the internet. The vendor issues it by hand. It contains the
  customer, seats, features and an end date, and does not need a check-in.

The [Lockroom Licence Agreement](licence-agreement.md) applies to both editions. The [Editions](editions.md) page lists
what each one includes.

## For customers

### Subscribing

1. Choose monthly or yearly billing and the number of members on the vendor's subscription
   page, then pay.
2. You receive an email with your **activation key** and a link to **manage your
   subscription**.
3. In Lockroom, open **Administration → Licence**, paste the key under **Subscription** and
   choose **Activate**.

Lockroom checks in with the licence server every six hours and receives a lease valid for 14 days. If it cannot reach the
server (an outage, a firewall change), enterprise features keep working until the lease expires. **Check now** tries
again at once. If the licence server says the subscription is no longer active, enterprise features are turned off at
once.

With the link in your email you can see your subscription, cancel it (it stays active until the end of the period you
paid for), or get a new activation key. When you get a new key, the old one stops working. You need a new key to move
Lockroom to a new server. One activation key works on one Lockroom server at a time.

### Offline keys

Open **Administration → Licence → Offline licence key**, paste the key and choose **Install
licence**. While an offline key is valid it takes precedence over a subscription.

### What a licence covers

The page shows who the licence is for, how many member and guest seats are in use and how many you have, which
enterprise features are on, and until when.

- **Seats:** active members count against the seat limit. Bots and livechat visitors never count, and guests have their
  own limit. When all seats are in use, new members cannot join until a seat becomes free or the licence is extended.
  Lockroom never deactivates anybody to free a seat.
- **When a licence ends** (expired, cancelled, unpaid or removed), chat keeps working and most Enterprise features are
  turned off. [Editions](editions.md#when-a-licence-ends) lists what keeps working and what stops.

