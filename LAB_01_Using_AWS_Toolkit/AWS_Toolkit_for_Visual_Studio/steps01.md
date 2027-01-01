# Launch an EC2 Instance from Visual Studio

1. Open Visual Studio and select skip or add account.
2. Start Visual Studio.
3. Continue without code.
4. Go to __View__ menu and select __AWS Explorer__.
5. There are various services available. Go to desired service, here __Amazon EC2__ select/click to expand to view the actions available for service.
6. Select __Key pairs__ under __Amazon EC2__ service and select __view__.
7. On __EC2 key pair__ tab view, select __Create Key pair__ to create key pair and type the name for key pair.
8. The key pair is ready to create, now click __OK__.
9. Right click on __Instance__ under __EC2 Instance__, select __Launch Instance__.
10. Here we're going to launch Window EC2 Instance. Window Instance are available in __Advanced__ button on the __Quick Launch__ window. Leave the default settings and click on __Advanced__ button.
11. In the __Image Selection window__, on the __Viewing__ dropdown section, select __Amazon Image__, and then filter by using AMI_name prefix of __Window_Server-2025-English-Full-Base__, Select the latest image include date YYYY.MM.DD.
12. In __AMI Options__ change Instance type t3.small, leave the others default and press next to continue.
13. In __Storage Option__, choose Default and press __Next__ to continue.
14. In next screen is __Tags__, you can optionally add tags but for now no needed, So click __Next__.
15. Now in __Security__ Window, select the key pairs earlier you created and select your default security group. Click __Next__ to continue.
16. In __Review__ window, you can review your settings and click __Launch__ to create Instance.
17. You should now able to view running EC2 Instance from within Visual Studio.
18. Now log into EC2 Instance using Remote Desktop. Right click on the running instance and then click on __Get Windows Passwords__.
19. The __Windows Administrator Password__ shows the decrypted Administrator password.
20. Right click on the running instance and select __Open Remote Desktop__.
21. Enter the login credentials which we retrieved from the __Windows Administrator Password__ and click __OK__.
22. Now you will see a prompt that lets you allow your IP address in the security group where the instance was launched. Click __OK__ button to continue.
23. On the __Remote Desktop Connection__ Screen, select __Connect__ and click to continue.
