# Zuban Language Centre — Client Guide

Ye premium sample website client ko bechne ke liye tayyar hai. Ek hi `index.html` file hai, CSS/JS andar hi hai, koi bahar ki image ya server nahi chahiye.

## Naam, number aur qeematein badalna
1. `index.html` kholein.
2. Neeche `<script>` ke shuru mein `CLIENT SETTINGS / CONFIG` wala block dhundein.
3. Wahan badlein:
   - `business` — business ka naam
   - `whatsapp` — client ka WhatsApp number, mulk code ke saath (maslan 923001234567)
   - langs (months, fee) aur quiz sawal
4. Page par dikhne wala naam/number badalne ke liye purane naam aur 0305 8545286 ko Find & Replace kar dein.

## Sample data
Har qeemat ke saath "Sample" likha hai. Client ka asal data dalne ke baad ye lafz hata sakte hain. Koi jhoote reviews ya stats nahi dalay gaye.

## Booking kaise ati hai
Customer interactive hisaab (calculator/picker) karke form bharta hai, live slip banti hai, aur submit par poori booking seedha client ke WhatsApp par jati hai. Payment ke liye JazzCash / Easypaisa / Cash ka zikr page par hai.

## Publish karna (CodeAIBC)
Zip file CodeAIBC mein Import karein — zip ke top level par `index.html` aur `README.md` hain. Kisi bhi static hosting par bhi chalegi.
