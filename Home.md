### KEmail
Kemail is a lightweight email-client for a Kindle-Paperwhite (second generation). Its features are:  
* Managing different email-storages and its identities.
* Sending and receiving emails with the IMAP-Protocol graphically.
* Viewing emails locally after synchronization over internet.

todo-list:  
* OpenPGP-encryption-decryption-support for emails
* Improve design of graphical user interface

### background / project story
Currently there weren't any email clients for the kindle from which I heared. So I decided to write one on my own, mainly inspired by the many enhancements deployed by the [mobileread-community](http://www.mobileread.com/forums/forumdisplay.php?f=150). Since the kindle only supports an outdated sub-language of JAVA 1.4 the task was more complicated than I thought previously. 
### credits
[MobileRead-community](http://www.mobileread.com/forums/forumdisplay.php?f=150), especially:  
* Yifanlu, Yossarian17, Niluje and everyone else involved in the jailbreak for 5.0.x - ?.?.? firmware.  
* Ixtab - _For the kindlet jailbreak (contained in the [Mobileread Kindle Kit](http://www.mobileread.com/forums/showthread.php?t=233932),source available at [GIT-repository](https://bitbucket.org/ixtab/kindletjailbreak)) and for the CollectionManager([Project-home](http://www.mobileread.com/forums/showthread.php?t=186305),[GIT-repository](https://bitbucket.org/ixtab/ktcollectionsmgr)), where my GUI stoles some pieces of code_   
* Twobob Ixtab Stepk Niluje - _for the Kindle unified application launcher ([Project-Home](http://www.mobileread.com/forums/showthread.php?t=203326),[GIT-repository](https://bitbucket.org/ixtab/kindlelauncher/src))_   

And finally:
* Queen - _for the [musical support](http://www.youtube.com/watch?v=1pm4fQRl72k)_

### security advices
Note that this implementation uses a lot of binary-code from which I can't guarantee that it is save, because I havn't checked it personally. Also the amazon's framework, from which the application is started, isn't completly trustworthy.  


### [getting started](getting-started)
### [building kemail](building-kemail)
