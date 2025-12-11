# Orvaga - Business Payment Compliance Platform

## Overview

Orvaga is a neutral third-party business payment compliance platform that ensures vendors receive invoice payments within 31–45 days, without chasing, reminders, or lending.

## Technology Stack

- **Framework**: Next.js 16 with App Router
- **UI Components**: shadcn/ui
- **Styling**: Tailwind CSS v4
- **Database**: MySQL (schema provided)
- **Charts**: Recharts
- **Authentication**: JWT (mock implementation)

## Project Structure

\`\`\`
orvaga/
├── app/
│   ├── layout.tsx                 # Root layout
│   ├── globals.css               # Global styles with design tokens
│   ├── page.tsx                  # Home redirect
│   ├── landing/                  # Landing page
│   ├── auth/                     # Authentication pages
│   │   ├── login/
│   │   ├── signup/
│   │   └── forgot-password/
│   ├── dashboard/                # Dashboard pages
│   │   ├── vendor/
│   │   ├── client/
│   │   └── admin/
│   └── api/                      # API routes
│       ├── auth/
│       ├── invoices/
│       ├── reputation/
│       └── escrow/
├── components/
│   ├── landing/                  # Landing page components
│   ├── dashboard/                # Dashboard components
│   ├── auth/                     # Auth components
│   └── ui/                       # shadcn/ui components
├── lib/
│   ├── types.ts                  # TypeScript types
│   ├── api-client.ts             # API client utilities
│   ├── mock-data.ts              # Mock data for development
│   └── utils.ts                  # Utility functions
├── scripts/
│   └── db-schema.sql             # Database schema
└── public/                       # Static assets
\`\`\`

## Key Features

### 1. Landing Page
- Hero section with clear value proposition
- Problem and solution sections
- How it works flow
- Benefits grid
- Pricing tiers
- Professional footer

### 2. Authentication
- Sign up with company details (GST, PAN)
- Role selection (Vendor/Client)
- Mock JWT authentication
- Password reset flow

### 3. Vendor Dashboard
- Invoice upload and tracking
- Real-time status monitoring
- CSV export functionality
- Audit trail
- Performance metrics

### 4. Client Dashboard
- Payment reputation score (0-100)
- Pending invoice review
- Acknowledgement/dispute workflow
- Score trend visualization
- Extension request feature

### 5. Admin Panel
- Dynamic access links (auto-generated, expires on logout)
- Platform metrics and analytics
- Invoice activity charts
- Dispute queue management
- Escrow status tracking
- System notification logs

### 6. Compliance Workflow
- Day 0-30: Normal phase
- Day 31: Automatic compliance trigger
- Day 31-45: Compliance review with mandatory client response
- Day 45: Breach status if unresolved
- Optional escrow integration for faster release

## Database Schema

The application uses a comprehensive MySQL schema with the following tables:
- `companies` - Organization data
- `users` - User accounts
- `invoices` - Invoice records
- `acknowledgements` - Invoice acknowledgement/dispute records
- `reputation_scores` - Client reputation tracking
- `escrow_transfers` - Escrow transaction tracking
- `audit_logs` - System activity logs

See `scripts/db-schema.sql` for complete schema.

## API Routes

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/signup` - Create new account
- `POST /api/auth/logout` - Logout

### Invoices
- `GET /api/invoices` - List invoices
- `POST /api/invoices` - Create invoice
- `GET /api/invoices/[id]` - Get invoice details
- `POST /api/invoices/[id]/acknowledge` - Acknowledge invoice
- `POST /api/invoices/[id]/dispute` - Dispute invoice
- `POST /api/invoices/[id]/extension` - Request extension

### Reputation
- `GET /api/reputation/[companyId]` - Get reputation score
- `GET /api/reputation/[companyId]/history` - Score history

### Escrow (Mock)
- `POST /api/escrow` - Create escrow transfer
- `POST /api/escrow/[id]/release` - Release escrow funds

## Design System

### Color Palette
- **Primary**: Soft Blue (oklch 0.45 0.15 240)
- **Secondary**: Light Grey (oklch 0.92 0 0)
- **Muted**: Neutral Grey (oklch 0.85 0 0)
- **Accent**: Softer Blue (oklch 0.52 0.12 240)
- **Status Colors**: Green (paid), Yellow (pending), Orange (compliance), Red (breach)

### Typography
- **Headings**: Geist Bold
- **Body**: Geist Regular
- **Mono**: Geist Mono

## Environment Variables

\`\`\`env
NEXT_PUBLIC_API_URL=http://localhost:3000/api
DATABASE_URL=mysql://user:password@localhost:3306/orvaga
JWT_SECRET=your-secret-key
OIN_SECRET=your-long-random-secret-string-minimum-32-characters
NODE_ENV=development
\`\`\`

**Important**: The `OIN_SECRET` environment variable is required for OIN card cryptographic validation. It should be:
- At least 32 characters long
- A random, secure string
- Never committed to source control
- Set in your deployment environment (Vercel, etc.)

## Development

\`\`\`bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
\`\`\`

## Production Deployment

1. **Database Setup**: Run `scripts/db-schema.sql` on your production MySQL instance
2. **Environment Variables**: Configure all env vars in Vercel/hosting platform
3. **Authentication**: Replace mock auth with real JWT validation
4. **Email Integration**: Add email service for notifications
5. **Payment Gateway**: Integrate real escrow PSP (Razorpay, Stripe, etc.)
6. **Monitoring**: Set up application monitoring and error tracking

## Admin Panel Security

The admin panel implements a dynamic link system:
- Generates unique access links for each session
- Links expire on tab close/logout
- Each link is single-use for additional security
- Links sent via Gmail App Password for authorized access
- No persistent admin credentials stored in browser

To enable email link distribution:
1. Set up Gmail App Password in environment
2. Configure email templates
3. Implement email sending in auth flow

## Mock Implementation Notes

This is a production-ready scaffold with:
- ✓ Complete UI/UX
- ✓ Database schema
- ✓ API route structure
- ✓ Mock authentication
- ✗ Real database integration (configure per deployment)
- ✗ Real payment processing (integrate PSP)
- ✗ Real email service (add SendGrid/Mailgun)

## Future Enhancements

- Real-time WebSocket notifications
- Mobile app (React Native)
- Advanced analytics and reporting
- Machine learning for fraud detection
- Multi-currency support
- Vendor portal customization
- White-label options
- API for third-party integration

## Support

For issues or questions, contact: support@orvaga.com

---

**Orvaga** - Business Payments, On Time. Every Time.
