As of release 1.19.2-v1.13.0 No Chat Report offers new client-sided feature - chat encryption. You can encrypt messages you exchange with other people using a secret key, preventing eavesdropping and effectively alleviating the danger of chat reporting.

## How to use
Encryption can be configured by right-clicking on the button No Chat Reports adds in the right corner of the chat screen:
![image](https://user-images.githubusercontent.com/47505981/192138820-0e0a545f-34ef-4410-89f3-38489e108c1c.png)

When you do so for the first time, you will be greeted by a screen like this:
<img src="https://user-images.githubusercontent.com/47505981/192138857-fdd5cbd7-52ed-4cd2-889d-5441734c3054.png" width="1000"/>

Clicking "Proceed" will bring you to the configuration screen itself:
<img src="https://user-images.githubusercontent.com/47505981/192139153-3f76fe47-e422-4c02-abd0-e5740d903a66.png" width="1000"/>

Let's break down what each element of it does:
1) This is the field where you would enter encryption key. It has to fit particular format dependent on chosen algorithm. If no key is provided, default one supplied by the mod itself will be used and displayed here;
2) Validation status of the key. Green checkmark lets you know that key you have entered is valid, red crossmark will indicate that it is not;
3) This button can be used to generate random key, which will fit the format of selected algorithm;
4) If you're not happy with generating and passing around random keys, you can opt to use a passphrase instead. Unlike the key - there are no particular restrictions on passphrase format. Same passphrase will always produce the same key for a given algorithm;
5) Checkmark that controls whether your public chat messages should be encrypted. If this is unchecked - only messages sent via commands will be affected (which commands is decided by the config, more on that further);
6) This button allows you cycle through different supported encryption algorithms. You can hover the button anytime to read short description of currently selected algorithm:<br/><img src="https://user-images.githubusercontent.com/47505981/192139658-158d789a-0815-48ed-ab84-651456e5feac.png" width="800"/>
7) Saves the changes and exits the screen. To exit without saving changes you can press <kbd>Esc</kbd>.

For starters it is recommended that you leave encryption algorithm at default and generate a random key to encrypt your messages. Once you're happy with your configuration, you can press "Done" and be put back into chat screen. Now you can left-click on encryption button to actually enable encryption. When encryption is enabled it will look like this:

![image](https://user-images.githubusercontent.com/47505981/192139998-fcf49f57-f67e-4d23-abc5-bbb2860a3e27.png)

You can left-click it again at any time to turn encryption on and off. Configuration you have set up will persist until you change it, even across game restarts; you won't need to reconfigure things every time you enable the feature.

Now that encryption is active - let's try to actually send the message into the chat:

![image](https://user-images.githubusercontent.com/47505981/192140153-e56a9707-dbda-45aa-8668-8f46162b1d82.png)

Upon being sent it will display like this:

![image](https://user-images.githubusercontent.com/47505981/192140201-cf765316-4611-4df2-bc76-84f28eab8c78.png)

That might not look particularly encrypted, but rest assured - it is. You can hover the lock icon to see what people without the No Chat Reports installed and encryption enabled with appropriate secret key will see:

![image](https://user-images.githubusercontent.com/47505981/192140404-562bf8e7-abcb-4551-9bfc-314b9cff7b1a.png)

This is also exactly how the message will appear in server console:
```
[12:59:54] [Server thread/INFO] (Minecraft) <Player588> gwZnkzO5aBmUcY0BpIz/ApCNNkzp7g==
```

### Encryption with commands