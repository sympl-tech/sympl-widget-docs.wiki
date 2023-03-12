# Install Sympl Widget in your WooCommerce app

## Objective

This document demonstrates how to integrate Sympl Widget into your WooCommerce shop.

## Requirements

In order to integrate Sympl Widget in your WooCommerce shop, you need:

- Access to the WordPress admin of your shop with the ability to install plugins.
- Download this [JSON File](https://drive.google.com/file/d/16eEb3IUEcQQ7Hddl65GDYJQDBA2pE0ed/view?usp=share_link), which will be used with a plugin to install the Sympl widget on your shop.
- your store code which can be acquired from your business partner at Sympl.

## Integration Steps

1. log in to WP admin

![image10](https://user-images.githubusercontent.com/19143624/223451327-d9245217-ae9e-472b-83be-fbe22b2d93dd.png)

2. Go to Plugins 

![image12](https://user-images.githubusercontent.com/19143624/223451703-acea25f0-b961-4382-a10c-f3445f4b35e1.png)

3. Click on Add New from the sidebar or the button on the top left beside the Plugins header, search for Code Snippets and install it. ( if you already have this plugin installed skip to step 5)

![image3](https://user-images.githubusercontent.com/19143624/223451911-2abf361f-55d0-4608-8e00-9d52cdb61148.png)

4. After it finishes installing, click on Activate button

![image9](https://user-images.githubusercontent.com/19143624/223451995-fe610e98-909d-4fd6-9a1f-5b230f35f67a.png)

5. You will be taken back to the installed plugins page, Click on the **snippets** link under the Code Snippets plugin

![image5](https://user-images.githubusercontent.com/19143624/223452130-73ae9e81-b926-4d6f-9b2b-f1ce1f01e933.png)

6. You will be taken to the snippets page with some snippet examples, Click on Import 

![image1](https://user-images.githubusercontent.com/19143624/223452237-6f3146ce-0ce3-4371-832f-674d077d6a3e.png)

7. In the Duplicate Snippets section choose the value of “Replace any existing snippets with a newly imported snippet of the same name.” as shown below in the screenshot and click on Choose Files button 

![image7](https://user-images.githubusercontent.com/19143624/223452393-bb94f98c-f03a-4a2f-9c68-ea7b10f3b68a.png)

8. Choose the sympl-widget.code-snippets.json file you downloaded in the Requirements section

9. Click on Upload Files & Import

![image4](https://user-images.githubusercontent.com/19143624/223452652-5f17ab90-b294-4d2d-bc95-9ee02776ca68.png)

10. Go back to the All Snippets page, and you will find a new snippet imported called “append sympl widget after product price”, toggle the switch beside the name to activate it.

![image8](https://user-images.githubusercontent.com/19143624/223452781-3b08723e-83e2-429b-b98f-2f16fbe41315.png)

11. Click on the Edit button below the snippet name 

![image11](https://user-images.githubusercontent.com/19143624/223453539-e6c4e7e3-a0f3-4d5a-bda9-f59670d05749.png)

12. You will be taken to a page like the one below, this is a simple text editor.
Go to **line 8** and find the text highlighted in the **red box** shown below, The last 3 digits in that text are what we care about, those numbers represent the configuration of your brand/store at Sympl. 
Replace the 3 digits with the value acquired from your business partner at Sympl. And click on the save changes button.

![image6](https://user-images.githubusercontent.com/19143624/223453727-ae8de6d4-f1de-454e-b14d-174dbb8671f2.png)

13. Go to your E-commerce website and navigate to any product page, you will find Sympl widget appended after (under) the Price element.

<img width="855" alt="image2" src="https://user-images.githubusercontent.com/19143624/223453828-f00b5fa1-9dce-4e1d-9c44-3d0b4d8f3a63.png">

## show widget in cart page
sympl widget isn't exclusive to product pages, in fact, you can use it anywhere on your site; cart drawer, cart page, bundle page, etc..

in those pages, you can make use of cart variant that shows a different message that fits in those scenarios, to do so repeat the above steps from step 6 to step 12 with this [JSON File](https://drive.google.com/file/d/1MLVULYiBHyEbUGXLiguOuNzWimzAuk4_/view?usp=share_link)
