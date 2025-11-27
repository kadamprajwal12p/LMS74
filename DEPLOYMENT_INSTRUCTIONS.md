# cPanel Deployment Instructions

## Problem Fixed
Document view aur download ka issue fix ho gaya hai. Ab base path `/License/` properly handle ho raha hai.

## Steps to Deploy on cPanel

### Step 1: Build the Project
```bash
npm run build
```

Ye command `dist/` folder mein production-ready files create karega.

### Step 2: Upload to cPanel

#### Files to Upload:
1. **dist/** folder ki sari files → `public_html/License/` mein
2. **api/** folder → `public_html/License/api/` mein
3. **public/uploads/** folder (agar already documents hain) → `public_html/License/uploads/` mein

#### cPanel File Structure (Final):
```
public_html/
└── License/
    ├── index.html          (dist se)
    ├── assets/             (dist se)
    ├── .htaccess           (public se)
    ├── api/                (backend files)
    └── uploads/            (ye folder maintain karna hai!)
        ├── clients/
        ├── vendors/
        └── company/
```

### Step 3: Important Notes

1. **uploads/** folder ko preserve karein:
   - Agar pehle se documents upload hain, to uploads folder ko delete na karein
   - New deployment ke waqt uploads folder ko backup lein

2. **Permissions check karein**:
   ```
   uploads/         → 755
   uploads/clients/ → 755
   uploads/vendors/ → 755
   ```

3. **.htaccess file** public/ folder se copy karein:
   - Ye file already base path `/License/` ke liye configured hai

### Step 4: Testing

Deploy karne ke baad test karein:
1. Client/Vendor detail page open karein
2. Eye icon par click karein
3. Document properly load hona chahiye

## Troubleshooting

Agar abhi bhi issue aaye:

### Issue: Documents load nahi ho rahe

**Check karein:**
1. File path browser console mein: `/License/uploads/clients/...` hona chahiye
2. Actual file exist karti hai: `public_html/License/uploads/clients/` mein check karein
3. Permissions sahi hain: File Manager mein dekhe