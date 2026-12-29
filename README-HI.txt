NEXORA V2 - REAL AI BACKEND

IMPORTANT: Gemini API key ko index.html mein kabhi mat daalein.

1. Is folder ko GitHub repository mein upload karein.
2. Netlify dashboard mein Add new site > Import an existing project > GitHub se repository connect karein.
3. Netlify site dashboard > Site configuration (ya Project configuration) > Environment variables mein jaayein.
4. Nayi variable banayein:
   Key: GEMINI_API_KEY
   Value: Google AI Studio wali aapki secret API key
5. Save karein.
6. Deploys mein jaakar Trigger deploy > Deploy site karein.
7. Live website par Create page kholein aur mission generate karein.

Agar site pehle Netlify Drop se deploy ki thi, to static Drop upload mein serverless function deploy nahi hota. Real AI ke liye Git-connected Netlify deploy zaroori hai.

API key ko kisi ke saath share na karein. Netlify par usage limits/alerts set karein aur Gemini API usage/billing check karein.
