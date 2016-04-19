# 1) Introduction:

The Amazon Payment is a Hybris extension that gives one more powerful option payment for your customers.   
This extension will help your customers shop quickly, safely and securely. Your customers can pay on your website without re-entering their payment and address details. All Amazon transactions are protected by Amazon’s A-to-z Guarantee. 

# 2) Requirements:

**Hybris version:** Hybris 5.1.x.x to Hybris 5.5   
**Storefront accelerator:** You must have a storefront or a custom storefront installed, the extension has been tested on the hybris B2C accelerator   
**Responsivity:** Amazon connector requires bootstrap libraries for layout and resposivity 

# 3) Installation of Amazon Payment extension

The process of amazon installation is split in 9 simple steps, as you can see below:

1.Download the **Amazon Payment extension** package in Hybris store.

2.Unpack the file in your Hybris's custom folder directory. If you do not have a custom folder in your **${HYBRIS_BIN}** directory, create one, or leverage your preferred naming convention for hybris extensions. 

3.Update the localextension.xml file, adding the lines code bellow:

     <extension name="amazoncore"/>
     <extension name="amazonpayment"/>
     <extension name="amazonloginaddon"/>
     <extension name="amazonpaymentaddon"/>
     <extension name="amazonhmc"/>
     <extension name="amazonhmcaddon"/>
     <extension name="amazonrest"/>

4.Run ant command with following parameters:

`ant addoninstall -Daddonnames="amazonpaymentaddon,amazonloginaddon" -DaddonStorefront.yacceleratorstorefront= "yacceleratorstorefront"`

5.Update the **spring-security-config.xml** file from your store front. Open the file and find the `<security:authentication-manager>` tag and then insert the following line: 
`<security:authentication-provider ref="amazonAuthenticationProvider" />` 
like snippet code bellow:

     <security:authentication-manager alias="authenticationManager">
     <security:authentication-provider ref="amazonAuthenticationProvider" />
     <security:authentication-provider ref="acceleratorAuthenticationProvider" />
     </security:authentication-manager>

6.After updating your Storefront/Website, you must to build Hybris system using 
`ant clean all` command.

7.After built successful, start up your Hybris server and then update using **Hybris Administration Console**:

1.	In update page, it is necessary to keep **Update running system** and **Clear the hMC configuration from the database** options as checked, like image:   
![1](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/1.png)   

2.	Scroll down the page and find and check the following applications:   
![2](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/2.png)

3.	Click in **update** button to start the Update System.

8.**This is an important step:** In **project.properties** from your storefront project, add following value in `csrf.allowed.url.patterns` property:

`/[^/]+(/[^?]*)+(ipnhandler)$`

Note that the values in `csrf.allowed.url.patterns` property are separeted by comma.

9.Restart the server.

# 4) After Installation

After installation you should import the following files via hAC:

`amazonpaymentaddon/resources/amazonpaymentaddon/import/essentialdata_amazonpaymentaddon.impex`

`amazonloginaddon/resources/amazonloginaddon/import/essentialdata_amazonloginaddon.impex`

It is necessary to copy the contents of both files and paste then at **impEx Import** in hAC **(Console>>impEx Import)**. Do it in two steps, first  to `essentialdata_amazonpaymentaddon.impex` and then to `essentialdata_amazonloginaddon.impex`.

**Please note:** You must to update the `essentialdata_amazonpaymentaddon.impex` and  `essentialdata_amazonloginaddon.impex` file, please set the **contentCatalog**  property before running this impex.

After that it is necessary to copy and paste the snippet code below in **impEx Import** as well:

`INSERT_UPDATE StandardPaymentMode;code[unique=true];name[lang=de];name[lang=en];description[lang=de];description[lang=en];active;paymentinfotype(code);amazon;Amazon;Amazon;Amazon;Amazon;true;AmazonPaymentPaymentInfo`

# 5) Setting AmazonConfig property

In Hybris Management Console (hMC) ‣ Amazon Control Panel ‣ right click in Amazon Config ‣  Create [Amazon Config]   
![3](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/3.png)

## 5.1) Basic Settings 
You must check **Basic Settings** tag first, fill out those fields with your Amazon Payments seller credentials. You can find them in the Amazon Seller Central account.   
![4](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/4.png)

## 5.2) General Settings 
In **General Settings tag**, it is possible to enable or disable **Amazon Payments** with a unique click, and define easily basic setting of the extension.   
![5](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/5.png)

**Operation Mode:** It is possible to switch between following option of **Amazon Payment's** operation mode:   
•	LoginAndPay:   
•	PayOnly:     
•	LoginOnly: 

**Enable Sandbox:** Enable or disable Sandbox mode with only one click. If enabled, set **Amazon Payment** as test service environment. Refer to the **Amazon Payment** documentation to get more information about the sandbox environment. In general, sandbox mode should be enabled for development and staging environments for testing and always has to be disabled for production environments. Never show the sandbox buttons and widgets to buyers in your live environment.

**IPN Merchant URL:** This auto-generated value shall be entered in the Merchant URL field of the Integration Settings in your Amazon Seller Central in case you plan to use IPN. If you use more than one store view in your Hybris installation, the IPN endpoint URL will be shown after selecting appropriate store view scope.

## 5.3) Login Settings
Login Settings tag configure the **Amazon Payment's** Login service.   
![6](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/6.png)

**Request Complete Delivery Address:**  Enable or disable option to request the complete delivery address from shipping.

**Exclude Packstation Delivery:** It is possible to enable or disable the option to exclude the packstation delivery from shipment. 

**Account Matching Strategy:**  This service must be enabled if you want to create customer accounts in your Hybris shop when order is placed and to make sure that any of the orders paid with **Amazon Payment** extension will be never a guest order.

**Manual Addition On First Login:** If enabled, the customer needs to fill this in first login.

**Checkout Strategy:** It is possible to switch checkout strategy between normal (Hybris default) or Amazon Only.

## 5.4) Advanced Settings
Advanced Setting tag to configure specific properties on Amazon Payment service   
![7](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/7.png)

**Normal Checkout:** Disable or enable normal checkout in shipment.

**Authorization Mode:** Is possible switch authorization mode between the following options:   
•	**AutomaticSynchronous**: Indicate a synchronous authorization behavior, its mean that amazon authorization will aways return **Open** or **Declined** as status.   
•	**AutomaticNonSynchronous**: In this mode, the Authorize operation always returns a **Pending** status in API response and you must listen to our Instant Notification to obtain the final processing status (**Open** or **Declined**).   
•	**ManualNonSynchronous**: The order reference is created only. Authorization must be requested manually by clicking _Authorize_ button on the order preview page in hMC.   

**Capture Mode:** It represents the movement of funds from the buyer to your account   
•	**Immediate**: The capture request will happen when the authorization returns.   
•	**Shipment**: The capture request will happen the order is marked as shipped.   
•	**ManualCapture**: The request capture must be requested manually by clicking _Capture_ button on the order preview page in hMC.   

**ERP Mode:** If enabled, it is assumed that after order reference creation rest of the payment processing steps will be handled by merchant’s external ERP system. **Do not use** _ERP mode_ unless your ERP system supports Amazon Payments transactions processing.

**IPN Reception:** If you don’t have a valid SSL certificate in your shop or due to any other reason you don’t want to use IPN, you can set how often status of the different object shall be polled from Amazon Payments servers. Note that the cron must be setup for your shop for periodic triggering routines that poll payment data.

**Order Status On Successful Authorization:** Set status when the order is marked as authorized.

**Order Status Successfull Shipping:** Set status when the order is marked as shipped.

## 5.5) Log Settings
Active **Amazon Payment's** log service.   
![8](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/8.png)

**Active log:**  Enable or disable log service with only one click.

## 5.6) Apearance Settings
In **Apearance Settings** tag it is possible to customize the Amazon's components available.   
![9](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/9.png)

**Pay Button Size:** Switch button size between following options:   
•	Small   
•	Medium   
•	Large   
•	Big   

**Pay Button Color:** Switch button color style between following option:   
•	Gold   
•	Gray   
•	Lightgray   
•	Ink   

**Address widget height:** Configure  in pixel the height's Address component of Amazon.

**Address widget width:** Configure in pixel the width's Address component of Amazon.

**Login Button Size:** As “Pay Button Size” the options available are the same.

**Login Button Color:** As “Pay Button Color” the options available are the same.

**Payment widget height:** Configure in pixel the height's Payment component of Amazon.

**Payment widget width:** Configure in pixel the width's Payment component of Amazon.

## 5.7) Administration
In **Administration** tag is shown an overview about Amazon Config update.   
![10](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/10.png)

# 6) Update Base Store

1.	To update the Base Store open your Hybris Management Console (hMC) and find in left menu: Base Commerce ‣ Base Commerce   
![11](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/11.png) 

2.	Choose the Bases Store that you want to install the **Amazon Payment** extension and then select **Administration** tab.

3.	In **Unbound** session, find the **amazonConfig** property and click in the magnifying glass.   
![12](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/12.png)

4.	Click in **Search** button:   
![13](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/13.png)

5.	You can double click in first element result to select the **AmazonConfig**.   
![14](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/14.png)

6.	Please note, now the **amazonConfig** property have a new value. You must click in save icon to update your Base Store.

# 7) AmazonPaymentInfo

The **AmazonPaymentInfo** is a feature that is able to handle the amazon order, you can access it.    
In Hybris Management Console (hMC) ‣ Amazon Control Panel ‣ Amazon PaymentInfo   
![15](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/15.png)

You can looking for an amazon order, in **Search** page and double click on this order.    
Click in **Amazon** tag.    
You can check **Amazon** tag. Note that you have an overview information about the order selected and may improve some behavior in respective sections:

## In Order info section:   
![16](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/16.png)

**Close Button:** Order must have **Open** or **Suspended** status. You cannot request new authorizations when the order reference is in the **Closed** state. Captures on existing authorizations are still allowed. Refunds on captures are also still allowed.

**Cancel Button:**  Capture does not need to have the **Pending**, **Completed** or **Closed** status, Order must have **Open** or **Suspended** status. You can cancel an order only if no money has been captured or charged on the order reference. Any pending authorization will be canceled and no new payment operations will be allowed in the future.

## In Authorization Info section:   
![17](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/17.png)

**Authorize Button:** Reserves a specified amount against the payment methods stored in the order reference.   

**Close Button:** The authorization can be closed by calling the **CloseAuthorization** operation, by calling the **CancelOrderReference** operation, or it can be closed by Amazon.   

You cannot request captures against an authorization that is in the **Closed** state.   
In the event of a partial capture, the remaining amount will be credited back to the order reference.

## In Capture Info section:   
![18](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/18.png)   

**Capture Button:** Captures funds from an authorized payment instrument.

## In Refund Info section:   
![19](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/19.png)

**Refund button:** Refunds a previously captured amount.

# 8) Adding Amazon CMS Component

## 8.1) Adding the AmazonPaymentComponent and AmazonLoginAddonto in respective content slot via hMC

1.	In Hybris Management Console (hMC) ‣ WCMS ‣ Pages   
![20](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/20.png) 

2.	Search for and select the **cartPage**.   
![21](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/21.png) 

3.	In **Property** tab, right click in **Page Template** property and click in **edit**.   
![22](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/22.png)

4.	Here, you can choose any available content slot, we advise Section 1 slot. Double click on selected slot.   
![23](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/23.png)

5.	In **Content Slot Name**, you must add the **Content Type**  into component Slot. Right click on **Valid component** type and  click on **“Add component Type”**.   
![24](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/24.png) 

6.	Search by **“AmazonPaymentButtonComponent”** and double click in result to add the component in component slot, don't forget to click in save button to update.   
![25](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/25.png)

7.	After **Cart Page** updated, is necessary to add the **AmazonLoginComponent** into **Login page**, like the **Cart Page** is necessary find and update the **Login Page** as image below:   
![26](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/26.png)

8.	In **Property** tab, right click in value **Page Template** property and click in edit.   
![27](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/27.png)

9.	Here, you can choose any available content slot, we advise Section 1 slot. Double click on selected slot.   
![28](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/28.png)

10.	In **Content Slot Name**, you must add the **Content Type** into component Slot. Right click on **Valid component** type and  click on **“Add component Type”**.   
![29](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/29.png) 

11.	Search by **AmazonLoginComponent** and double click in the result to add the component in component slot, don't forget to click **save** button to update.   
![30](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/30.png)

## 8.2) Using Amazon components via cmscockpit

1.	Login in the **cmscockpit**

2.	In the left navigation menu, select hybris Site and hybris **Content Catalog / Staged**

3.	First, find the **“cart Page”** and then in selected section click in “**+**” button, a window will open, select **AmazonPayButtonComponent**   
![31](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/31.png)

4.	Click on **Create a new Item**   
![32](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/32.png)

5.	Click on **done** button

6.	The **AmazonPayButtonComponent** is already added into section, but unsynchronized, like image below   
![33](https://github.com/FHBrasil/AmazonEX/blob/feature-amazonhybris5.5/img_HybrisModuleDocumentation/33.png)

7.	Click in the red cycle to synchronize the component with the Online version.

8.	Do the same steps above to **AmazonLoginComponet** in **LoginPageTemplate**

# Appendix A

The **AmazonPaymentsAdvancedService.jar** (v 2013-01-01) delivered by Amazon uses the **gson-1.4 library**, which generates conflict with hybris' native version (**gson-2.2.4**).   
To solve the conflicts between the versions, the Message class was deleted at **gson-1.4.jar** file and rewritten inside **amazonpayment** package.

