# Domain Glossary — StayBook

> **Status:** Baseline draft for team review.
> **Purpose:** One shared vocabulary for requirements, design, database, API and UI work. Terms retain the assignment's Persian wording because the source document is Persian.
> **Source:** Original assignment §3–§24. **Related:** [Conceptual domain model](conceptual-domain-model.md) · [Business rules](../requirements/business-rules.md)

## 1. Core actors

| Term | Persian (assignment) | Definition |
|---|---|---|
| **User account** | حساب کاربری / کاربر | An identity that can authenticate and act in one or more roles. |
| **Role** | نقش | A set of capabilities and access rights. The assignment requires at least Guest, Host and System Administrator; each role accesses only what belongs to it (§4 p. 7). |
| **Guest** | مسافر | A user who searches for, books and pays for accommodations, manages bookings and reviews. |
| **Host** | میزبان | A user who registers and manages one or more accommodations and receives income. |
| **System administrator** | مدیر سامانه | A user who oversees the platform: users, catalogue, approvals, policies, financial supervision, reports and audit. |

> A single account may be both **Guest** and **Host** at the same time without registering twice (§3 p. 4; §4 p. 7). Administrator composition is an open question (OQ-21).

## 2. Geography and catalogue

| Term | Persian (assignment) | Definition |
|---|---|---|
| **Country** | کشور | Top level of the geographic hierarchy. |
| **Province** | استان | Belongs to exactly one country. |
| **City** | شهر | Belongs to exactly one province. |
| **Geographic location** | موقعیت جغرافیایی | The country/province/city link for an accommodation, accompanied by an exact address and geographic coordinates (§5 p. 7). |
| **Accommodation** | اقامتگاه | An independent, bookable unit (for example villa, apartment, suite, cottage, eco-tourism accommodation) with its own calendar and pricing (§3 p. 4; §7 pp. 8–9; §8 pp. 9–10). |
| **Accommodation type** | نوع اقامتگاه | A manageable category of accommodation (villa, apartment, suite, cottage, eco-tourism, or any new defined type). Must be data, not a fixed schema enum (§6 p. 8). |
| **Amenity / equipment** | امکانات و تجهیزات | A manageable facility an accommodation offers (for example pool, parking). Must be data, not fixed columns. |
| **Physical attributes** | مشخصات فیزیکی | Number of rooms, beds, bathrooms and floor area. |
| **Standard capacity** | ظرفیت استاندارد | Base number of guests covered by the accommodation's price; the threshold above which extra-guest fees may apply (§6 p. 8; §8 p. 10). |
| **Maximum occupancy** | حداکثر ظرفیت پذیرش | Maximum number of guests the accommodation accepts. |
| **House rules** | قوانین اقامت | Rules and restrictions set by the host for the accommodation. |
| **Check-in / check-out time** | ساعت ورود و خروج | The permitted arrival and departure times recorded on the accommodation. |
| **Accommodation review status** | وضعیت بررسی | Pending review, approved (تأیید شده) or rejected (رد شده). |
| **Accommodation activity status** | وضعیت فعالیت | Active (فعال) or inactive (غیرفعال). Only an accommodation that is both approved and active is public and bookable (§6 p. 8). |

## 3. Calendar, pricing and discounts

| Term | Persian (assignment) | Definition |
|---|---|---|
| **Calendar** | تقویم | The per-accommodation view of dates that are free, blocked or reserved (§7 p. 8). |
| **Blocked date** | تاریخ مسدودشده | A date the host has made unavailable for booking. Must not overlap a valid reservation. |
| **Stay range** | بازه اقامت / تاریخ ورود و خروج | The requested check-in and check-out dates. Covers nights from check-in inclusive to check-out exclusive. |
| **Night** | شب | The unit of accommodation pricing and availability. A guest's check-out date may equal the next guest's check-in date (§7 p. 9). |
| **Base price** | قیمت پایه | Price per night when no special pricing rule applies. |
| **Pricing rule** | قانون قیمت‌گذاری | A rule that sets a nightly price by weekday, weekend, holiday/occasion, season or specific date(s). Multiple rules may apply to one night; a documented priority resolves them (§8 p. 10). |
| **Extra-guest fee** | هزینه نفرات اضافه | Charge for guests beyond standard capacity (basis per night vs per stay is an open question, OQ-12). |
| **Final amount** | مبلغ نهایی | Sum of nightly prices for the stay, plus extra-guest fees, minus valid discounts. Must never be negative. Frozen at booking (§8 p. 10; §9 p. 11). |
| **Discount** | تخفیف | A reduction defined by a host for their own accommodations or by an administrator for the whole platform. Its cost is borne by the host; the amount after discount is the commission basis (§9 p. 11). |
| **Discount code** | کد تخفیف | A public code (for everyone) or private code (for specific users) associated with a discount. |
| **Discount usage** | سابقه استفاده از تخفیف | The record that a specific user used a discount for a specific booking; constrained by total and per-user limits (§9 p. 10). |

## 4. Booking and money

| Term | Persian (assignment) | Definition |
|---|---|---|
| **Booking / reservation** | رزرو | A confirmed right to stay at an accommodation for a date range, created atomically with payment. Has a unique tracking identifier. |
| **Tracking identifier** | شناسه پیگیری | A unique identifier for each reservation (§11 p. 12). |
| **Reservation status** | وضعیت رزرو | Exactly one of: **Approved** (تأیید شده — confirmed), **In Progress** (در حال اقامت — staying), **Completed** (تکمیل شده), **Cancelled** (لغو شده). Invalid transitions are forbidden (§11 p. 12). |
| **Wallet** | کیف پول | The in-system Toman credit account owned by each user. All booking payments and refunds go through wallets; no real bank gateway is required (§3 p. 4; §12 p. 13). |
| **Test deposit** | شارژ آزمایشی | A simulated wallet top-up whose success or failure is recorded; failure does not change the balance (§12 p. 13). |
| **Transaction** | تراکنش مالی | An immutable record of a balance-affecting event (payment, refund, host income, commission, test deposit, etc.) with type, amount, time and reference. Never applied twice (§12 p. 13). |
| **Escrow account** | حساب واسط | The holding account where a guest's booking payment is kept before it is split between the host and the platform (§3 p. 5). |
| **Commission** | کمیسیون | The platform's share of a reservation payment, computed from the amount actually paid after discount (or the amount remaining after refunds). |
| **Host share / host income** | سهم میزبان / درآمد میزبان | The portion of a reservation payment credited to the host's wallet when the settlement condition is met. |
| **Refund window / release deadline** | مهلت بازگشت وجه | The period during which the guest may cancel with a refund. Under the default policy it is 72 hours from the time of payment; the host share is released at the earlier of this deadline's expiry or the start of the stay (§3 p. 6; §13 p. 14). |
| **Cancellation** | لغو رزرو | Voiding a reservation before the stay starts, while status is `Approved`. |
| **Refund** | بازگشت وجه | Money returned to the guest's wallet on cancellation, according to the elapsed-time tiers. |
| **Penalty (non-refunded amount)** | جریمه / مبلغ بازگشت‌داده‌نشده | The portion of the amount actually paid kept from the guest on cancellation. |
| **Cancellation policy** | سیاست لغو رزرو | The uniform, platform-wide rule mapping elapsed time since payment to refund percentage. The version effective at booking time is preserved for that reservation (§14 pp. 14–15). |
| **Installment payment** | پرداخت اقساطی | Optional bonus feature: paying a booking in scheduled installments from the wallet, with the booking confirmed only after a successful down payment (§23 p. 23). |

## 5. Engagement, reporting and governance

| Term | Persian (assignment) | Definition |
|---|---|---|
| **Review** | نظر | A guest's written evaluation of a completed stay; at most one per reservation (§15 p. 15). |
| **Rating** | امتیاز | The score associated with a review across criteria such as cleanliness, amenities, host behaviour, listing accuracy and value for money. |
| **View event** | بازدید | A record that an accommodation detail page was viewed, with accommodation ID, timestamp and user ID when logged in (§16 p. 16). |
| **Favourite / wishlist** | فهرست علاقه‌مندی‌ها | A guest-managed list of saved accommodations (§10 p. 11). |
| **Popularity** | محبوبیت | A sort/report notion. The assignment does not define the metric — see OQ-13. |
| **Occupancy rate** | نرخ اشغال | A report metric; its exact formula (and whether blocked dates count) must be agreed — see FR-58 notes. |
| **Sensitive administrative action** | عملیات مدیریتی حساس | An administrator action requiring an audit record of who did it, when and what (§17 p. 17). |
| **Audit log** | سوابق فعالیت / گزارش عملیات | The recorded history of user/admin actions and changes. |
| **Sample data** | داده نمونه | Representative seed data delivered with the final project (§24 p. 24). |
| **Sprint** | اسپرینت | A one-week Agile iteration. The assignment contradicts itself on whether there are five or seven — see OQ-01. |

## 6. Disambiguation notes

| Pair | Distinction |
|---|---|
| Guest vs Host vs User | Guest and Host are capabilities a single User account may hold simultaneously. Do not create separate login accounts for each role (BR-01). |
| Accommodation `Approved` vs Reservation `Approved` | Accommodation approval is an admin review state. Reservation `Approved` means confirmed/paid (see OQ-02). Context matters when reading the assignment. |
| `Rejected` (accommodation) vs `Cancelled` (reservation) | Rejected applies to an accommodation submission; Cancelled applies to a confirmed reservation before stay start. |
| Standard capacity vs maximum occupancy | Standard capacity is the price-included guest count; maximum occupancy is the hard limit. |
| Escrow account vs wallet | Wallets belong to users. The escrow account holds a guest's booking payment until the split condition is met. Neither is a real bank account. |
| Refund vs host income | Refund returns money to the guest on cancellation; host income is the host's share credited after the settlement condition. Commission is the platform's share. |
| Commission vs host share | They are complementary parts of the amount actually paid (after discount, or after refund on cancellation). |
| `Test deposit` vs host income | Test deposits are simulated top-ups for demonstration; they are not reservation income or refunds (OQ-15). |
| Blocked date vs blocked account | Blocked date = host-unavailable calendar date; blocked account = administrator-disabled user account (OQ-16). |
