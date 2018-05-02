This module will allow admin to view all the Products Details and edit them.Also the create  button present at the top will redirect the admin to the Add Products Page  which is described in the Add Product Section.If the Product is of Type **Download** while creating the Product,a Download Button will appear to download it either from the Github or the Filesystem.

To edit a product Go to **Admin Panel> Products >All Products >Edit**

Various option in this page are briefly described below:

**Name:**  This option displays the Name of the Product that is to be edited.

**Type:**  This displays the Type of the Product that is to be edited 

**Group**  This option displays the group to which the product to be edited belongs.

**Description** This option diplays the description of the product which is to be edited

**Image**  This option allows the admin to select an image for the Product.

**File retrieval** This containes two Radio Buttons

 * **Github** 
       When this radio button is selected that means the admin  wants to retrive his files from Gihub Repository where the selected product is located.In Order to do that the admin need to enter The Github owner and the Repository Name of that owner. The latest version of that Product is automatically updated from the repository when the user saves the details.
Remember that the Admin has to to enter his Github details by going into **Settings > Github** for this to automaticallu update the version No. and also to download the product from that repository.

 * **Filesystem**
       When this radio button is selected that means the admin wants to add and retrieve his files from his filesystem.A Datatable is displayed at the bottom bottom of the page where an option for **Add Files** is there at the right-top.When that button is selected ,a modal  pops up which asks for various details for the file that is to be added.
     In this popup various fields like **Product Name ,Title,Description, Version ,Files** is present which need to be entered .The file uploaded here gets saved into the filesystem which can later be retrieved  when the product is downloaded.

**Require Domain** If this checkbox is checked while creating the product it will appear as checked and the domain will be required else the vice versa

**Shopping Cart Link:** This option displays the shopping cart link entered while creating thhe product

**Subscription:** This products displays Wheather Subscription will be created for the product or not

**Allow Multiple Quantity:** This determines wheather multiple quantities of a single product can be added or not in the client Panel.It can be edited from here.

**Taxes:** This option displays  all the tax types that were entered while creating the product.More taxes can be added or deleted from here from the dropdown list.

**Plans(Add New)** New plans for that product can be entered here.Information like Product name. their price value in their respective currency can be added here.Plans can either be created from here or from the plans section in Products.