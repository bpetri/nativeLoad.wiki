# Why QR?
We needed a way to easily configure the celix framework and we researched some possibilities. Eventually we had two choices, NFC or QR. 
***
### NFC vs QR
Why NFC?  
- More secure transaction
- More options
- Tag is reusable  

Why QR?
- Cheaper
- More phones can use it
- Larger distance  
  
Eventually we decided to go with the QR-code. It eventually came down to the fact that not every phone has a NFC reader and almost all phones have a camera. We also weren't that interested in the security aspect of NFC.

### Implementation
We made a program that can run on all systems to create QR-codes. We can store enough data on them to configure the celix framework. When an QR-code is generated it is shown on the screen but a image is also saved on the computer so you can print it.

In the application itself a library is used to scan the QR-code. We do an intent to a ScanActivity and it opens the camera. If a QR-code is scanned it returns the result to the activity that called the ScanActivity.

