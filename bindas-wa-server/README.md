# Bindas AI — WhatsApp Server

## Setup
1. Deploy to Railway
2. Set environment variables:
   - SUPABASE_URL
   - SUPABASE_KEY
3. Open the app URL → Scan QR code
4. Done!

## API Endpoints
- GET / — QR Code page
- GET /api/status — Connection status
- POST /api/send-message — Send message
- POST /api/groups/:groupId/add — Add to group
