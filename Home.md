### KEmail
Kemail is a lightweight email-client optimized for a Kindle-Paperwhite II (second generation). Its features are:  
* Managing different email-storages and its identities.
* Sending and receiving emails with the IMAP-Protocol graphically.
* Viewing emails locally after synchronization over internet.

Todo-list:  
* OpenPGP-encryption-decryption-support for emails
* Improve design of graphical user interface

### Background / Project story
Currently there weren't any email clients for the kindle from which I heared. So I decided to write one on my own, mainly inspired by the many enhancements deployed by the [mobileread-community](http://www.mobileread.com/forums/forumdisplay.php?f=150). Since the kindle only supports an outdated sub-language of JAVA 1.4 the task was more complicated than I previously thought. 
### Credits
[MobileRead-community](http://www.mobileread.com/forums/forumdisplay.php?f=150), especially:  
* Yifanlu, Yossarian17, Niluje and everyone else involved in the jailbreak for 5.0.x - 5.4.4.2 firmware.  
* Ixtab - _for the kindlet jailbreak (contained in the [Mobileread Kindle Kit](http://www.mobileread.com/forums/showthread.php?t=233932),source available at [GIT-repository](https://bitbucket.org/ixtab/kindletjailbreak)) and for the CollectionManager([Project-home](http://www.mobileread.com/forums/showthread.php?t=186305),[GIT-repository](https://bitbucket.org/ixtab/ktcollectionsmgr)), where my GUI stole some pieces of code_   
* Twobob,Ixtab,Stepk,Niluje - _for the Kindle unified application launcher ([Project-Home](http://www.mobileread.com/forums/showthread.php?t=203326),[GIT-repository](https://bitbucket.org/ixtab/kindlelauncher/src))_   

And finally:
* Queen - _for the [musical support](https://www.youtube.com/watch?v=HgzGwKwLmgM&html5=1)_

### Security advices
Note that this implementation uses a lot of binary-code from which I can't guarantee that it is "save", because I haven't checked everything for leaks or bugs. Additionally, the amazon's framework, from which the application is launched, isn't really trustworthy.  


### [Getting started](getting-started)
### [Building kemail](building-kemail)
