# ZimFarm-Connect — Product Requirements Document (PRD)

## 1. Project Overview
**Goal:** Build a mobile marketplace app that connects Zimbabwean farmers directly to customers (households, retailers, and restaurants) with simple ordering and communication.  
**MVP Scope:** Focus on core features that allow farmers to list produce and buyers to place orders. Payments and logistics will be simplified in the first version.

---

## 2. Target Users
### Farmers
- Smallholder farmers with limited tech experience.
- Need a simple way to list products, get orders, and receive payments.
- May have intermittent internet access.

### Customers
- Households, vendors, restaurants looking for fresh produce.
- Want a reliable way to find local farmers and buy produce directly.

---

## 3. User Roles & Permissions
| Role     | Permissions                                                                 |
|----------|----------------------------------------------------------------------------|
| Farmer   | Signup/Login, Manage Profile, Add/Edit/Delete Products, Receive Orders     |
| Customer | Signup/Login, Browse/Search Products, Place Orders, Chat with Farmers      |
| Admin    | Verify Users, Monitor Listings, Manage Orders, Remove Spam or Duplicate Listings |

---

## 4. MVP Features

### Farmer Features
1. **Authentication**: Sign up / log in via email or phone number.
2. **Profile Management**: Name, farm location, contact info, profile picture.
3. **Product Listing**:
   - Add new products: name, description, price, quantity, unit, photo.
   - Edit or delete products.
4. **Order Management**:
   - Receive new orders.
   - Accept or decline orders.
   - Mark order as completed.
5. **Chat**: Simple messaging system with buyers (optional in MVP if time is tight).

### Customer Features
1. **Authentication**: Sign up / log in via email or phone number.
2. **Browse/Search Products**: Filter by crop type, location, price.
3. **View Farmer Profiles**: See contact info and farm location.
4. **Place Order Requests**: Specify quantity, confirm with farmer.
5. **Chat**: Communicate directly with farmers to finalize orders.

---

## 5. Database Schema (Supabase)

### Users Table
- `id`: uuid, primary key
- `full_name`: text
- `phone`: text, unique
- `role`: enum('farmer', 'buyer', 'admin')
- `location`: text
- `created_at`: timestamp

### Products Table
- `id`: uuid, primary key
- `farmer_id`: references `users.id`
- `title`: text
- `description`: text
- `price`: numeric
- `quantity`: integer
- `unit`: text (kg, bundle, etc.)
- `photo_url`: text
- `available_from`: date
- `status`: text ('available', 'sold', 'unavailable')
- `created_at`: timestamp

### Orders Table
- `id`: uuid, primary key
- `product_id`: references `products.id`
- `buyer_id`: references `users.id`
- `farmer_id`: references `users.id`
- `quantity`: integer
- `total_amount`: numeric
- `status`: enum('pending','confirmed','completed','cancelled')
- `payment_status`: enum('unpaid','paid','disputed')
- `created_at`: timestamp

---

## 6. Technical Stack

| Component | Technology |
|-----------|------------|
| Frontend  | Expo React Native (TypeScript) |
| Backend   | Supabase (Auth + Database + Storage) |
| Payments  | EcoCash Manual (Phase 1), EcoCash API (Phase 2) |
| Hosting   | GitHub + Expo + App Stores (iOS/Android) |
| Version Control | GitHub |

---

## 7. User Flows

### Farmer Flow
1. Register/Login → Verify phone/email
2. Create Profile → Add first product
3. Receive Order → Accept or Decline
4. Confirm payment → Mark order as completed

### Customer Flow
1. Register/Login → Browse products
2. View product details → Place order
3. Send payment via EcoCash (manual in MVP)
4. Chat with farmer → Pickup/Delivery arranged

---

## 8. Success Metrics
- Onboard 20 farmers in the first pilot.
- Recruit 50 buyers for pilot.
- Successfully complete 100+ orders.
- Payment success rate ≥ 90%.
- Collect user feedback for v1.1 improvements.

---

## 9. Roadmap

| Phase | Features/Focus |
|-------|----------------|
| MVP Pilot (Harare) | Farmers list products, buyers browse & order, manual payment |
| Phase 2 | Integrate EcoCash API, ratings, delivery/transport integration |
| Phase 3 | Expand to Bulawayo & Mutare, multilingual support, market analytics, premium features |

---

## 10. Notes
- Keep the interface simple and low-bandwidth friendly.  
- Focus on trust and transparency: accurate prices, verified farmers, clear product info.  
- Start with Harare pilot before scaling nationally.
