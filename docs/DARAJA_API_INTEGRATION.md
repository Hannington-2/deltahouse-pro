# Daraja API Integration Guide

## Overview
This guide explains how to integrate Safaricom's Daraja API (M-Pesa) with your RentFlow Pro software for automated rent collection in Kenya.

---

## Prerequisites

Before integrating M-Pesa, ensure you have:

1. **Safaricom Developer Account** - Register at [developer.safaricom.co.ke](https://developer.safaricom.co.ke)
2. **M-Pesa Shortcode** - Get from Safaricom (typically 6-digit business shortcode)
3. **M-Pesa Secret (Passkey)** - Available in your developer dashboard
4. **Consumer Key & Secret** - Generated when you create an app in the developer portal

---

## Environment Setup

Create a `.env` file in your project root:

```env
# M-Pesa Configuration (Daraja API)
MPESA_CONSUMER_KEY=your_consumer_key_here
MPESA_CONSUMER_SECRET=your_consumer_secret_here
MPESA_SHORTCODE=your_business_shortcode
MPESA_PASSKEY=your_passkey_here
MPESA_ENVIRONMENT=sandbox  # Use 'production' for live
MPESA_STK_SHORTCODE=your_stk_shortcode
MPESA_STK_CALLBACK_URL=https://yourdomain.com/api/mpesa/stk-callback
```

---

## Integration Steps

### Step 1: Install Required Dependencies

```bash
npm install axios crypto-js
```

### Step 2: Create M-Pesa Utility Module

Create a new file `mpesa.js` in your project:

```javascript
// mpesa.js - M-Pesa Daraja API Integration
const axios = require('axios');
const crypto = require('crypto-js');
require('dotenv').config();

const BASE_URL = process.env.MPESA_ENVIRONMENT === 'production' 
    ? 'https://api.safaricom.co.ke' 
    : 'https://sandbox.safaricom.co.ke';

// Generate Access Token
async function getAccessToken() {
    try {
        const auth = Buffer.from(
            `${process.env.MPESA_CONSUMER_KEY}:${process.env.MPESA_CONSUMER_SECRET}`
        ).toString('base64');

        const response = await axios.get(
            `${BASE_URL}/oauth/v1/generate?grant_type=client_credentials`,
            {
                headers: {
                    'Authorization': `Basic ${auth}`
                }
            }
        );

        return response.data.access_token;
    } catch (error) {
        console.error('Error getting access token:', error.response?.data || error.message);
        throw error;
    }
}

// Generate STK Push Password
function generateSTKPassword() {
    const timestamp = new Date().toISOString().slice(0, 19).replace(/[-:T]/g, '');
    const shortcode = process.env.MPESA_SHORTCODE;
    const passkey = process.env.MPESA_PASSKEY;
    
    const password = Buffer.from(`${shortcode}${passkey}${timestamp}`).toString('base64');
    return { password, timestamp };
}

// Initiate STK Push (Payment Request)
async function initiateSTKPush(phoneNumber, amount, accountReference, transactionDesc) {
    try {
        const accessToken = await getAccessToken();
        const { password, timestamp } = generateSTKPassword();

        const payload = {
            BusinessShortCode: process.env.MPESA_SHORTCODE,
            Password: password,
            Timestamp: timestamp,
            TransactionType: 'CustomerBuyGoodsOnline',
            Amount: Math.ceil(amount),
            PartyA: phoneNumber,
            PartyB: process.env.MPESA_SHORTCODE,
            PhoneNumber: phoneNumber,
            CallBackURL: process.env.MPESA_STK_CALLBACK_URL,
            AccountReference: accountReference,
            TransactionDesc: transactionDesc
        };

        const response = await axios.post(
            `${BASE_URL}/mpesa/stkpush/v1/processrequest`,
            payload,
            {
                headers: {
                    'Authorization': `Bearer ${accessToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );

        return response.data;
    } catch (error) {
        console.error('Error initiating STK Push:', error.response?.data || error.message);
        throw error;
    }
}

// Query STK Push Status
async function querySTKStatus(checkoutRequestId) {
    try {
        const accessToken = await getAccessToken();
        const { password, timestamp } = generateSTKPassword();

        const payload = {
            BusinessShortCode: process.env.MPESA_SHORTCODE,
            Password: password,
            Timestamp: timestamp,
            CheckoutRequestID: checkoutRequestId
        };

        const response = await axios.post(
            `${BASE_URL}/mpesa/stkquery/v1/query`,
            payload,
            {
                headers: {
                    'Authorization': `Bearer ${accessToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );

        return response.data;
    } catch (error) {
        console.error('Error querying STK status:', error.response?.data || error.message);
        throw error;
    }
}

// Register C2B Callback URL
async function registerC2BURL() {
    try {
        const accessToken = await getAccessToken();

        const payload = {
            ShortCode: process.env.MPESA_SHORTCODE,
            ResponseType: 'Completed',
            ConfirmationURL: 'https://yourdomain.com/api/mpesa/c2b-confirm',
            ValidationURL: 'https://yourdomain.com/api/mpesa/c2b-validate'
        };

        const response = await axios.post(
            `${BASE_URL}/mpesa/c2b/v1/registerurl`,
            payload,
            {
                headers: {
                    'Authorization': `Bearer ${accessToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );

        return response.data;
    } catch (error) {
        console.error('Error registering C2B URL:', error.response?.data || error.message);
        throw error;
    }
}

module.exports = {
    getAccessToken,
    initiateSTKPush,
    querySTKStatus,
    registerC2BURL
};
```

### Step 3: Create API Routes

Add these routes to your `server.js`:

```javascript
// server.js - Add these routes

// STK Push Endpoint
app.post('/api/mpesa/stk-push', async (req, res) => {
    try {
        const { phoneNumber, amount, accountReference } = req.body;
        
        // Validate phone number format (remove +254)
        const cleanPhone = phoneNumber.replace(/^254/, '');
        const formattedPhone = `254${cleanPhone}`;
        
        const result = await mpesa.initiateSTKPush(
            formattedPhone,
            amount,
            accountReference,
            'Rent Payment'
        );
        
        // Save checkout request ID to database for status tracking
        // This allows you to query the payment status later
        
        res.json({
            success: true,
            message: 'STK Push initiated successfully',
            data: result
        });
    } catch (error) {
        res.status(500).json({
            success: false,
            message: 'Failed to initiate payment',
            error: error.message
        });
    }
});

// STK Callback Handler (receives payment confirmation)
app.post('/api/mpesa/stk-callback', async (req, res) => {
    try {
        const callbackData = req.body;
        
        // Log the callback data for debugging
        console.log('STK Callback:', JSON.stringify(callbackData));
        
        const resultCode = callbackData.Body?.stkCallback?.ResultCode;
        const resultDesc = callbackData.Body?.stkCallback?.ResultDesc;
        const checkoutRequestId = callbackData.Body?.stkCallback?.CheckoutRequestID;
        
        if (resultCode === 0) {
            // Payment successful
            const metadata = callbackData.Body?.stkCallback?.CallbackMetadata?.Item;
            
            const amount = metadata?.find(i => i.Name === 'Amount')?.Value;
            const mpesaReceiptNumber = metadata?.find(i => i.Name === 'MpesaReceiptNumber')?.Value;
            const phoneNumber = metadata?.find(i => i.Name === 'PhoneNumber')?.Value;
            
            // TODO: Update payment record in database
            // - Mark rent as paid
            // - Update payment status
            // - Send confirmation SMS
            
            console.log(`Payment successful: ${mpesaReceiptNumber}`);
        } else {
            // Payment failed
            console.log(`Payment failed: ${resultDesc}`);
        }
        
        res.json({ success: true });
    } catch (error) {
        console.error('Error processing STK callback:', error);
        res.status(500).json({ success: false });
    }
});

// C2B Confirmation (for receive money)
app.post('/api/mpesa/c2b-confirm', async (req, res) => {
    try {
        const { TransID, TransAmount, TransTime, MSISDN, AccRef } = req.body;
        
        console.log('C2B Payment received:', { TransID, TransAmount, AccRef });
        
        // TODO: Process the payment
        // - Find tenant by account reference
        // - Update payment record
        
        res.json({ success: true, ResponseCode: 0 });
    } catch (error) {
        console.error('Error processing C2B:', error);
        res.json({ success: false, ResponseCode: 1 });
    }
});

// Check Payment Status
app.get('/api/payment/status/:checkoutRequestId', async (req, res) => {
    try {
        const { checkoutRequestId } = req.params;
        const result = await mpesa.querySTKStatus(checkoutRequestId);
        
        res.json({
            success: true,
            data: result
        });
    } catch (error) {
        res.status(500).json({
            success: false,
            message: 'Failed to query payment status'
        });
    }
});
```

### Step 4: Frontend Integration

Update your frontend to initiate payments:

```javascript
// payment.js - Frontend payment handling

async function initiateRentPayment(phoneNumber, amount, tenantId) {
    try {
        const response = await fetch('/api/mpesa/stk-push', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                phoneNumber: phoneNumber,
                amount: amount,
                accountReference: `RENT-${tenantId}`
            })
        });
        
        const data = await response.json();
        
        if (data.success) {
            alert('Please check your phone and enter your M-Pesa PIN');
            // Store checkoutRequestId for status checking
            localStorage.setItem('checkoutRequestId', data.data.CheckoutRequestID);
            
            // Poll for payment status
            checkPaymentStatus(data.data.CheckoutRequestID);
        } else {
            alert('Payment initiation failed: ' + data.message);
        }
    } catch (error) {
        console.error('Error:', error);
        alert('An error occurred. Please try again.');
    }
}

async function checkPaymentStatus(checkoutRequestId) {
    const maxAttempts = 30;
    let attempts = 0;
    
    const checkInterval = setInterval(async () => {
        attempts++;
        
        try {
            const response = await fetch(`/api/payment/status/${checkoutRequestId}`);
            const data = await response.json();
            
            if (data.data?.ResultCode === 0) {
                clearInterval(checkInterval);
                alert('Payment successful! Thank you for your rent payment.');
                location.reload();
            } else if (data.data?.ResultCode !== undefined && data.data?.ResultCode !== 0) {
                clearInterval(checkInterval);
                alert('Payment was cancelled or failed.');
            }
        } catch (error) {
            console.error('Status check error:', error);
        }
        
        if (attempts >= maxAttempts) {
            clearInterval(checkInterval);
            alert('Payment timeout. Please check your phone or contact support.');
        }
    }, 2000); // Check every 2 seconds
}
```

---

## Testing in Sandbox

### Using Test Credentials

1. Go to [developer.safaricom.co.ke](https://developer.safaricom.co.ke)
2. Create an app and get credentials
3. Use these test phone numbers:
   - `254708374881` - For successful payment simulation
   - `254709000000` - For failed payment simulation
4. Use any amount for testing

### Testing the Integration

```bash
# Test STK Push
curl -X POST http://localhost:3000/api/mpesa/stk-push \
  -H "Content-Type: application/json" \
  -d '{
    "phoneNumber": "254708374881",
    "amount": 1000,
    "accountReference": "TEST-001"
  }'
```

---

## Production Checklist

Before going live:

- [ ] Register production app on Safaricom Developer Portal
- [ ] Get production credentials (Consumer Key & Secret)
- [ ] Update `.env` with production values
- [ ] Set up SSL/HTTPS on your server
- [ ] Register production callback URLs
- [ ] Test with real M-Pesa transactions (small amounts)
- [ ] Implement proper error handling and logging
- [ ] Add SMS notifications for payment confirmations

---

## Important Notes

1. **Callback URLs must be HTTPS** - Safaricom requires secure URL