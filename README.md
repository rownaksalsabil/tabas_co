TABAS CO. – Your New Selection

A one-page website for TABAS CO., a handcrafted bakery in Dhaka, Bangladesh. Customers can browse brownies, cakes and jumbo donuts, design a custom order, read reviews, and send their order through Instagram.

Live site: https://rownaksalsabil.github.io/tabas_co/
Instagram: @tabas_company

Features
Single page with a fixed background photo that stays still while the sections scroll over it
Sticky navigation that highlights the current section and scrolls smoothly to each one
Best selling picks, a filterable menu, and a cake gallery with a lightbox viewer
Prices & perks for jumbo donuts, loyalty discounts and delivery details
Customise builder with a live preview (type, flavour, size, colour, occasion, text and date)
Our story and customer reviews as swipeable rows
Order tray: items are collected, then copied and sent to the Instagram chat in one tap
Responsive layout for phones, tablets and desktops, with light and dark mode support
Plain HTML, CSS and JavaScript. No framework, no build step, no npm packages
Project structure
tabas_co/
├── index.html      # the whole website (HTML, CSS and JavaScript)
├── img/            # all photos, the logo and the Instagram QR code
└── README.md
Run it locally

No installation is needed.

Option 1: double-click index.html to open it in your browser.

Option 2: in VS Code, install the Live Server extension, right-click index.html and choose Open with Live Server.

Option 3: from the project folder, run:

bash
npx serve

Then open the address it prints, usually http://localhost:3000.

Edit the content

All the content lives in index.html:

What to change	Where to look
Products and descriptions	the P=[ … ] list in the script
Jumbo donut box prices	the D=[[4,650],…] line
Cake gallery photos and captions	the G=[ … ] list
Customiser flavours	the FL={ … } object
Instagram and Facebook links	search for tabas_company and facebook.com/
Colours	the variables at the top of the <style> block (--ac is the gold accent)
Photos	replace files in img/ and keep the same file names
Deploy with GitHub Pages
Push the project to a GitHub repository.
Go to Settings → Pages.
Under Branch, choose main and / (root), then click Save.
After a minute or two, the site is live at https://<username>.github.io/<repository>/.
Update the site
bash
git add .
git commit -m "Describe your change"
git push
To do
[ ] Add real prices for brownies and cakes
[ ] Add the Facebook page link
[ ] Confirm availability of the Chocolate Indulgence cake and butter cookies
Credits

Photos and brand assets © TABAS CO. All rights reserved.
