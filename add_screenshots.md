# Quick Guide: Add Your Screenshots

## What You Need to Do

You have 5 screenshots from your application. You need to save them as PNG files in the `screenshots/` folder.

## The 5 Screenshots You Showed Me

Based on what I can see:

1. **Landing Page** - "Secure, On-chain Medical Bill Escrow" page with Connect Wallet button
2. **Freighter Popup** - Connection Request dialog
3. **Dashboard with 10,000 XLM** - Clinical Escrows page before payment
4. **Direct Payment Success** - 1000 XLM payment with success message
5. **Dashboard with 9,000 XLM** - Clinical Escrows page after payment

## Save Them With These Exact Names

```
screenshots/01_landing_page.png
screenshots/02_wallet_connect.png
screenshots/03_escrows_dashboard.png
screenshots/04_direct_payment.png
screenshots/05_after_payment.png
```

## After Saving

Run these commands:

```bash
# Go to your project folder
cd c:\Users\Shritesh\OneDrive\Desktop\R-4

# Check the screenshots are there
dir screenshots

# Add to git
git add screenshots/

# Commit
git commit -m "Add application screenshots"

# Push to GitHub
git push origin main
```

## Why Screenshots Aren't Showing on GitHub

The README file references the images, but the actual PNG files don't exist in the `screenshots/` folder yet. Once you save the 5 PNG files with the correct names, they'll display on GitHub.

## Verify

After pushing, check your GitHub repository:
- Go to https://github.com/rsuru800-ux/-MediTrust-On-Chain-Medical-Escrow-on-Stellar-Testnet
- Click on the `screenshots/` folder
- You should see 5 PNG files
- Go back and view README.md - the images should now display!
