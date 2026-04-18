# SPOMS - Supplier and Purchase Order Management System

Members
Dennis Lopez Jr
John Lester Poquita
Angel Rose Cepe
Jennifer Urboda

A Flask-based Supplier and Purchase Order Management System built to manage suppliers, purchase orders, payments, and reports using JSON storage.

## Project Modules

### Module 1: Supplier Management

This module is implemented and functional in the current code.

Features:
- Add new supplier
- View supplier list
- Update supplier information
- Delete supplier
- Search suppliers by text and status
- Display supplier details in the supplier list

How it works:
- The `suppliers` route loads supplier data from `data/suppliers.json`.
- `templates/suppliers.html` provides a searchable table and modal form for add/edit.
- The API endpoints `/api/suppliers` and `/api/suppliers/<sid>` handle create, update, and delete actions.

### Module 2: Purchase Order Management

This module is implemented and functional in the current code.

Features:
- Create new purchase order
- Select supplier from existing suppliers
- Add product/item and quantity
- Enter unit price
- Automatically compute subtotal and total
- Update order details/status
- Cancel purchase order via status field
- Track order status as Pending, Approved, Delivered, or Cancelled

How it works:
- The `orders` route loads data from `data/orders.json` and supplier names from `data/suppliers.json`.
- `templates/purchase_orders.html` provides a creation modal, order table, search, and status update interface.
- The API endpoints `/api/orders` and `/api/orders/<po_number>` handle order creation and updating.

### Module 3: Delivery and Receiving

This module is partially implemented through order status management.

Implemented behavior:
- Delivered items are tracked by the order `status` field.
- The `delivery` field records the expected or actual delivery date.
- Order completion is verified by setting status to `Delivered`.
- Delivery status can be updated through the order status edit workflow.

Note:
- There is no separate dedicated delivery-only route or receiving form in the current code.
- Delivery handling is currently integrated into purchase order status updates.

### Module 4: Payment Method Management

This module is implemented and functional in the current code.

Features:
- Record supplier payment
- Select payment method (`Bank Transfer`, `Check`, `Cash`)
- Update payment status (`Pending`, `Partial`, `Paid`)
- View payment history and status in a searchable table

How it works:
- The `payments` route loads data from `data/payments.json` and existing purchase orders from `data/orders.json`.
- `templates/payments.html` provides a payment-record modal, order selection, auto-fill supplier/total amount, and status editing.
- The API endpoints `/api/payments` and `/api/payments/<payment_id>` handle payment create and status updates.

### Module 5: Reporting

This module is implemented and functional in the current code.

Features:
- Purchase order reporting
- Displays orders grouped by status
- Summarizes totals for pending, delivered, and approved orders
- Excludes cancelled orders from the main purchase order report table

How it works:
- The `reports` route loads orders, payments, suppliers, and feedback data.
- `templates/reports.html` renders a report table and summary metrics derived from current order data.

## Usage

1. Run the app:

```powershell
python app.py
```

2. Open this URL in your browser:

```text
http://127.0.0.1:5000
```

3. Login with demo credentials or add new users manually in `data/users.json`.

4. Use the navigation menu to access:
- Suppliers
- Purchase Orders
- Payments
- Reports

## Notes

- Data is stored in JSON files under `data/`.
- The current code does not include a dedicated product/item master module; product details are entered directly on purchase orders.
- Delivery and receiving are managed through order status updates rather than a separate delivery workflow.

## Deployment on Render

This application is now configured for deployment on Render.com.

### Prerequisites

- GitHub account with the SPOMS repository pushed
- Render.com account (free tier available)

### Deployment Steps

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Configure for Render deployment"
   git push origin main
   ```

2. **Create a new Web Service on Render**
   - Go to https://dashboard.render.com/
   - Click "New +" and select "Web Service"
   - Connect your GitHub repository containing SPOMS
   - Select the branch to deploy (e.g., `main`)

3. **Configure the Service**
   - **Name**: `spoms` (or your preferred name)
   - **Environment**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
   - **Instance Type**: Free (or paid for better performance)

4. **Set Environment Variables** (Optional but Recommended)
   - In the Render dashboard, go to Environment
   - Add `SECRET_KEY` with a secure value (or leave blank to use default)
   - Add `FLASK_ENV` with value `production` to enable secure cookies

5. **Use render.yaml if desired**
   - This repository includes `render.yaml` so Render can use the correct build and start commands automatically
   - If you prefer manual setup, the steps above still apply

6. **Deploy**
   - Click "Deploy Service"
   - Render will automatically build and start your application
   - Check the logs to confirm successful deployment

### Important Notes for Production Use

**⚠️ Data Persistence**
- Since Render uses an ephemeral filesystem, JSON data files (in `data/`) will be reset on each deployment/redeploy
- For production use with persistent data, consider:
  - Migrating to PostgreSQL (Render offers managed PostgreSQL)
  - Using cloud storage (AWS S3, Azure Blob Storage) for file uploads

**⚠️ File Uploads**
- User-uploaded files (logos, backgrounds, profile pictures) in `static/images/` will be lost on redeploy
- For production use, integrate cloud storage solution

**Security**
- Always set a strong `SECRET_KEY` environment variable in Render dashboard
- Do not commit `SECRET_KEY` to version control
- The app automatically uses secure cookies (HTTPS) when `FLASK_ENV=production`

### Local Testing Before Deployment

Test the production configuration locally:

```powershell
# Install dependencies
pip install -r requirements.txt

# Set environment variables
$env:FLASK_ENV = "production"
$env:PORT = "5000"

# Run with gunicorn (production server)
gunicorn app:app --bind 0.0.0.0:5000
```

Then visit: `http://localhost:5000`

### Troubleshooting

- **Check Render Logs**: Click on your service in Render dashboard → Logs to see deployment/runtime errors
- **Verify PORT binding**: App binds to `PORT` environment variable; Render automatically sets this
- **Clear data**: If you need to reset all JSON data, redeploy the service (will reinitialize `data/` directory)
