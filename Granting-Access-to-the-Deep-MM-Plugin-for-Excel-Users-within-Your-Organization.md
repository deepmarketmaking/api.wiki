To enable the Deep MM Add-In from the Office Store for your company’s Excel install base as an IT administrator, follow these steps:

1. **Use the Microsoft 365 Admin Center**

Log in to the [Microsoft 365 Admin Center](https://admin.microsoft.com/) with your administrator credentials.
Go to Settings > Integrated apps.
Select Get apps for Excel, which will take you to the Microsoft AppSource.

2. **Search for the "Deep MM" add-in**

In AppSource, search for the add-in you want to enable. You can search by name or category.
Once you find the desired add-in, click on it, and select Get it now to start the installation process.

3. **Deploy the Add-in to Users**

After selecting the add-in, you’ll see options to deploy it to your users. Choose Admin Managed Deployment to manage access across your organization.
Configure the deployment options to specify which users or groups should receive access:
Entire organization: Makes the add-in available to all users.
Specific users or groups: Limits access to particular groups or users. You can assign the add-in to groups using Azure Active Directory if you have your users organized that way.

4. **Specify Deployment Options (Optional)**

You can configure additional options such as automatic pinning to the ribbon in Excel if it’s available for that add-in.
You may also be able to set permissions if the add-in requires them.

5. **Confirm Deployment**

Once configured, select Deploy. The add-in will automatically appear for the selected users within their Excel application, either immediately or within a few hours, depending on synchronization timing.

6. **Verify the Add-in is Available**

You or a test user can open Excel to check that the add-in is available under the Insert > My Add-ins menu or Home > Add-ins, depending on the add-in type.
Users may need to restart Excel or log in again to see the changes.
By using this method, you’ll ensure the add-in is centrally managed and easily accessible, minimizing setup needs for individual users.