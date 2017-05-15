This wiki entry will explain how the SharkNet app can be used and what you can or should expect.

## Technologies
We try to use any communication protocol provided by a mobile phone to exchange data.
Currently, *four* different technologies are supported (and used): **Mail, Wifi-Direct, Bluetooth and NFC**.

Wifi-Direct, Bluetooth and NFC are technologies to create a spontaneous lokal networks. Those networks have
a radius of under a centimeter (NFC) up to a hundred meters (WLAN). Sending data in lokal networks
requires no IT communication infrastructure (no Internet provider). That means, it is free of
charge and no digital traces are produced but on the mobiles phones.

Whenever possible, SharkNet uses lokal networks.

Larger distances are bridged by e-mail or by a SharkNet hop protocol which isn't yet implemented.
Have a look for details on communication protocols on that page.

### Mail
We are using Mail to send or retrieve Message if the users are not in the range to create an ad-Hoc network. *But why are we using the Mail Technology and not a normal Server to exchange the data?* The answer is that by forcing the user to enter the complete Mail Settings and even different Mail provider we can achieve that the messages will be send and retrieved by multiple servers an not just a single one. So it will be not that easy to restore a chat protocol if the messages are lying on different servers. That a decentralized Approach. During the Alpha phase we are allowing even the biggest Mail provider, but withing the next Releases we want to disallow the usage of theses providers. E.g. if all the users end up using their Google Mail to send their messages in SharkNet, all the chat conversations will be stored or leastwise send and retrieved on Google Servers. This is not the Approach we are aiming for.      
### Wifi-Direct
Wifi-Direct gave us the opportunity to find users that are nearby using the same Service. By Service I mean a DNS Discovery Service. Android allows us to create a DNS Service and also listening to Services published by other Devices nearby. This way we accomplished a Chat with users nearby. Within this published DNS we are storing information about the sending user and his MAC Address. This allows us to use Bluetooth to send the Data. *But why are we not using Wifi-Direct to send the Data?* During the review of the technologies we came to the conclusion that the usage of Wifi-Direct is too error prone and took too much time to establish a connection within the created network. SharkNet will be *mainly* being used by devices that weren't static objects. Users are moving and so it is important that connections to other users will be established as fast as possible.
### Bluetooth
So by publishing our MAC Address it will be possible for the other users to connect to us using an RFCOMM.
### NFC
By the Usage of NFC we removed any possibilities for Man-in-the-middle attacks during our key exchange. So any keys we are retrieving or sending will be transmitted using NFC. This means that is only possible to exchange keys by seeing each other!

## Components of the App  
The App is composed of multiple components:
* Startup
* Chat
* Contacts
* Radar
* PKI
* NFC (Key Exchange)

### Startup
[[/images/startup.png|width=300px]]   
The Startup allows you to create or choose an existing profile (During he stage of the pre-alpha version, using an existing profile is not possible).
Creating a new Profile consists of three things. You need to choose a Name for your profile and you can set an Image to be displayed as your profile image.  
[[/images/startup_name.png|width=300px]]
[[/images/startup_mail_address.png|width=300px]]  
After those things are added you will be guarded to the next section. This one ist far more advanced then the one before. This Time you will be asked for all the information regarding your mail account. There are fields for your mail itself, your SMTP and POP3 Username, password and server domain. This step is optional. You can proceed without using the mail, but this will just allow you to chat with users nearby!
### Navigation
After your Account was created or your old account was regenerated you can access the Navigation by pressing the so called *Burger menu* on the top left corner of the app or swiping from the left edge of your smartphone to the right. The Navigation will inherit all the components previously mentioned.  
[[/images/navigation.png|width=300px]]
### Radar
The first Component visible after loading the Account will be the Radar component.
The Radar will show you all Users nearby. Their Names and the last time you have seen them will be displayed on the screen. By clicking on one of the entries you will start a new Chat with the User.  
[[/images/radar.png|width=300px]]
### Chat
[[/images/chat_list.png|width=300px]]
[[/images/chat_new.png|width=300px]]  
If you switch to the Chat Component using the Navigation you will see a list of all Chats sorted by the date of the last received Message. Each Entry will display the Chat image, the Name of the Chat, and the author and the content of the last Message. There are two kind of chats within SharkNet. Group Chats and Chats between two Users. Chats with just a single other User besides you will have the Name and the Image of the other User.
It is also possible to create Chats by selecting the Users, the Name and the Image.  
[[/images/chat_detail.png|width=300px]]
[[/images/chat_detail_settings.png|width=300px]]  
The Detail View of the Chat looks nothing special to a User of other Chat apps. Each Message displays the content of the Message, the time of arrival, and the User who wrote the Message unless you wrote the Message.
There are just some differences to other Chat applications for Messages you received. Just beneath the Image of the Author there will be display on of three Symbols (Example can be seen in the first Screenshot of the Chat Detail View).   
There will be:
* the red Triangle with the Exclamation mark
* the grey triangle also with the Exclamation mark
* and the green Shield with a hook

The red triangle means that the Message or further the Author of the Message has not signed the Message. So we do net know if this is really the User he/she tells he/she is. The grey Triangle displays that this Message has a Signature of the Author attached, but we can not confirm that this Signature is not a fake. The green Shield however shows that there is a Signature and that we can approve it. So this whole message can be verified!  
[[/images/chat_detail_contact_lc.png|width=300px]]
[[/images/chat_detail_message_lc.png|width=300px]]
[[/images/message_detail.png|width=300px]]  
We also added the possibility to long click on either the Messages or the Users. Both will pop up a menu to further actions.
### Contacts
[[/images/contact_list.png|width=300px]]
[[/images/contact_detail.png|width=300px]]
### NFC
[[/images/nfc.png|width=300px]]  
As previously described the NFC Technology will be used as the way the exchange the keys. To use this method both Users need to have the App opened with the NFC Component. One of these Users needs to Initiate the Exchange by Pressing the Button. **It is important that just ONE! of the Users has to press the Button.**
This Exchange is bi-directional so both will send their key and all the Signatures they created themselves.
We set that Signature can only be created by receiving the Key during an Exchange using NFC. So our Chain of Trust will be quite short.
### PKI
[[/images/pki_list.png|width=300px]]
[[/images/pki_detail_1.png|width=300px]]
[[/images/pki_detail_2.png|width=300px]]  
All the Signatures we retrieved during the NFC Exchange are displayed withing the PKI Component. There will be a list of all Signatures. Each Entry will display how long this Signature is still valid, how many Users have signed it and if we signed it ourselves.