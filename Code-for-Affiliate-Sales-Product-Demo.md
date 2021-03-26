Code to copy and paste for product demos

demo-ad.js
```
export const ads = [
  {
    "productName": "Petal Bottle",
    "website": "https://withpetal.com/",
    "companyName": "Petal",
    "companyScore": 9.5,
    "price": 10.00,
    "productTags": [ {
      "tag": "soap",
      "weight": 0.8
    },
    {
      "tag": "soap-bottle",
      "weight": 0.8
    } ],
    "productURL": "https://withpetal.com/products/bottles?variant=39275361370198",
    "productImageURL": "https://cdn.shopify.com/s/files/1/0147/8875/5542/products/DSC_3612_1512x.jpg?v=1614304912"
  }
];
```
popup-shop.js
```
import { ads } from "./demo-ad.js";
// ...
function loadSponsor(productName) {
  let adToDisplay = null;
  if (productName.toLowerCase().includes("<PRODUCT TAG>")) {
    adToDisplay = ads[0];
  }
  if (adToDisplay.productURL) {
    document.getElementById("sponsor").style = "display:block;";
    document.getElementById("sponsorLink").href = adToDisplay.productURL;
    document.getElementById("sponsorProductName").textContent = adToDisplay.productName;
    document.getElementById("sponsorCompany").textContent = adToDisplay.companyName;
    document.getElementById("sponsorRating").textContent = adToDisplay.companyScore;
    document.getElementById("sponsorPrice").textContent = adToDisplay.price;
    document.getElementById("sponsorImg").src = adToDisplay.productImageURL;
    const fullheight = document.body.style.height.slice(0, -2) + HEIGHT_POPUP_SPONSOR;
    document.body.style = "height:" + fullheight + "px;";
    document.getElementById("submitLazyFeedback").style = "display:none";
  } else {
    document.getElementById("sponsor").style = "display:none;";
    document.getElementById("lazyFeedback").style = "display:block;";
  }
}
```