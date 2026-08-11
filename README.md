# How QR works? case study 
A technical case study explaining how QR codes work, their structure, data encoding, scanning process, error correction, security, and real-world applications.
## Introduction

<img width="348" height="233" alt="images" src="https://github.com/user-attachments/assets/fe2f9452-22bb-42b0-bae7-05bf36387bde" />


Quick Response(QR) is a 2-dimentional bar code, which stores information like text,urls,contact details,payment informations and wifi credentials.
These are introduced to provide greater storage capacity and faster scanner. Today QR is widely used in many countries.And QR is effeciently used in industries like retail industry, healthcare,transportation,upi payments.
  
## History of QR Codes

 QR is invented by Masahiro Hara in 1994. He was an engineer at Toyota Group.The technology was originally developed to improve the tracking of automotive components during manufacturing process.
  Traditional one-dimensional barcodes had limited storage capacity and required a specific scanning direction. so to overcome these they created qr code.

   <img width="770" height="500" alt="QR-codes-a-secret-history-blog-thumbnail" src="https://github.com/user-attachments/assets/41bfdfbe-2a78-4a3a-902c-23505aeaac25" />

 
## What is a QR Code?

The information is stored in form of balck and white square modules arranged within a square grid.Unlike traditional one dimensional barcodes (stores data only horizontally),QR stores data horizontally and vertically .  
A QR code can store various types of data, including:
-> Website URLs  
-> Plain text  
-> Contact information (vCard)  
-> Phone numbers  
-> Email addresses  
-> Wi-Fi login credentials  
-> Payment information  
-> Geographic locations  
-> Event details  
It have the ability to be scanned and decoded rapidly,even when viewed frlm different angles or when the part of qr code is damaged!!

## Types of QR Codes

 <img width="576" height="288" alt="images" src="https://github.com/user-attachments/assets/3666c43f-97e5-4f74-84a8-41a14d0b2692" />


There are 2 types of QR codes 
**1.Static QR code   
2.Dynamic QR code**  
1.Static QR code: Permanently stores data within QR code.Information cannot be edited or updated.
uses:  
           -> wifi credentials   
           -> contact informmation  
           -> personal websites  
           -> educational material  
2.Dynamic QR code: Stores a short redirect link instead of actual information.Inforamtion can be updated.  
uses:  
           -> Marketing campaigns   
           -> Event registrations  
           -> Digital Payments  
           
## Structure of a QR Code

<img width="500" height="290" alt="how-qr-codes-work-structure" src="https://github.com/user-attachments/assets/e95995f5-ae78-43f7-b335-e8331ef66b15" />


 QR code is a clever grid of black-and-white squares that quickly shares links, menus, or text with your phone's camera. It relies on specific hidden markers—like corner squares for direction, a blank white border to isolate the code, and built-in error backup—to scan instantly and accurately every single time.
 Key Parts of a QR Code  
 -> *Quiet Zone*: The empty white border around the edge. It tells your phone's camera where the code starts and stops so it doesn't get confused by background.    
 -> *Finder Patterns*: The three big squares in the corners. These tell your scanner right away which way is up, down, or sideways.   
 -> *Alignment Pattern*: A smaller square tucked near the bottom right. It straightens things out if the code is bent, warped, or printed on a curved surface.  
 -> *Timing Patterns*: Tiny rows of alternating black and white dots. They act like a ruler to map out the grid size for your scanner.  
 -> *Format Information*: A small section that whispers the rules being used, like how strict the error correction is or how the pattern is scrambled.  
 -> *Version Information*: A tag used on larger, complex codes (starting at Version 7) to tell the phone how much data is packed inside.  
 -> *Data & Error Correction Area*: The main puzzle of dots carrying the actual message. It also includes backup data so the code still works even if it gets scratched or dirty.

## How Data is Stored

<img width="472" height="649" alt="images" src="https://github.com/user-attachments/assets/f2f1bd25-e6e3-47ea-abf7-cb02063e3964" />


QR codes store information as a pattern of black and white squares called **modules**. Before being stored, the data is converted into **binary (0s and 1s)** using an appropriate encoding mode.

# Data Modes

* *Numeric*: Stores numbers only (0–9).  
* *Alphanumeric*: Stores letters, numbers, and selected symbols.  
* *Byte*: Stores text, special characters, and UTF-8 data.  
* *Kanji*: Stores Japanese Kanji characters efficiently.  

# Data Encoding Process

1. The input data is converted into binary.  
2. Error correction data is added.  
3. The binary data is arranged into the QR code's data area.  
4. The final pattern of black and white modules forms the QR code.  

This encoding process enables QR codes to store information efficiently while remaining readable even if part of the code is damaged.  


## How QR Codes are Generated

A QR code is generated through a series of steps that convert information into a scannable pattern.  

1. **Enter the Data:** The user provides information such as a URL, text, contact details, or payment information.  
2. **Encode the Data:** The data is converted into binary format using the appropriate encoding mode.  
3. **Add Error Correction:** Extra error correction data is included to ensure the QR code remains readable even if partially damaged.  
4. **Arrange the Data:** The encoded data and error correction bits are placed into the QR code's data area.  
5. **Generate the QR Code:** The final pattern of black and white modules is created and can be saved or printed for use.  

This process produces a QR code that can be scanned quickly and accurately by compatible devices.  


## How QR Codes are Scanned

<img width="711" height="431" alt="images" src="https://github.com/user-attachments/assets/75eafeee-3016-4c47-9bfc-a2f7fc688892" />



When a QR code is scanned, the device follows these steps:

-> *Capture the Image*: The camera captures the QR code.  
-> *Detect the QR Code*: The scanner identifies the finder patterns and determines the code's orientation.  
-> *Decode the Data*: The black and white modules are converted back into binary data, and error correction is applied if needed.  
-> *Display the Information*: The decoded information, such as a website link, contact details, or payment request, is displayed or opened on the device.  

This entire process usually takes only a fraction of a second, making QR codes fast and convenient to use.  

## Error Correction

  <img width="710" height="430" alt="images" src="https://github.com/user-attachments/assets/36fb1a34-4d31-4232-a00e-a2d64135b153" />


QR codes use **Reed–Solomon Error Correction** to recover data if the code is partially damaged, dirty, or obscured. This technology adds extra information to the QR code, allowing scanners to reconstruct missing or corrupted data.

There are four error correction levels:

| Level | Data Recovery |
| ----- | ------------: |
| **L** |  Up to **7%** |
| **M** | Up to **15%** |
| **Q** | Up to **25%** |
| **H** | Up to **30%** |

Higher error correction levels improve reliability but reduce the amount of data that can be stored.

Thanks to error correction, QR codes can often still be scanned successfully even when part of the code is damaged.


## Advantages

* **Fast Scanning:** Can be scanned quickly from different angles.  
* **High Data Capacity:** Stores more information than traditional barcodes.  
* **Error Correction:** Remains readable even if partially damaged.  
* **Easy to Use:** Can be scanned using most smartphones without special equipment.  
* **Cost-Effective:** Simple to generate, print, and distribute.  
* **Versatile:** Supports text, URLs, contact details, payment information, Wi-Fi credentials, and more.  
* **Wide Applications:** Used in digital payments, marketing, healthcare, education, transportation, and inventory management.  

## Limitations of QR Codes

* **Requires a Scanner:** A smartphone or QR code scanner is needed to read the code.  
* **Security Risks:** Malicious QR codes can redirect users to phishing or fraudulent websites.  
* **Limited Data Capacity:** Large amounts of data make the QR code more complex and harder to scan.  
* **Print Quality Matters:** Damaged, blurred, or low-quality QR codes may not scan correctly.  
* **Internet Dependency:** Some QR codes, such as those linking to websites or online services, require an internet connection.  


## Security Risks

Although QR codes are convenient, they can also be misused by attackers.

-> *Phishing Attacks*: Fake QR codes may direct users to fraudulent websites that steal personal or financial information.  
-> *Malicious Downloads*: Some QR codes can lead to harmful files or applications.   
-> *Fake Payment QR Codes*: Attackers may replace genuine payment QR codes with their own to divert money.   
-> *Privacy Concerns*: Scanning unknown QR codes may expose users to unwanted tracking or data collection.   
Safety Tips:
           -> Scan QR codes only from trusted sources.  
           -> Verify the website URL before opening it.  
           -> Avoid downloading files from unknown QR codes.  
           -> Use a trusted QR scanner that previews links before opening them.  

## Real-World Applications

QR codes are widely used across various industries because they provide a fast and convenient way to access information.

*Digital Payments*: Used by payment apps for quick and secure transactions.  
*Retail*: Provides product information, discounts, and promotional offers.  
*Healthcare*: Stores patient information and helps track medicines.  
*Transportation*: Used for e-tickets, boarding passes, and travel passes.  
*Education*: Shares study materials, assignments, and online resources.  
*Marketing*: Directs customers to websites, advertisements, and social media pages.  
*Inventory Management*: Tracks products and manages stock efficiently.  

## Conclusion

<img width="376" height="500" alt="images" src="https://github.com/user-attachments/assets/18cf3a7c-94c5-4cbd-bbef-db6655593f26" />


QR codes have become an essential technology for sharing information quickly and efficiently. Their high data capacity, fast scanning, and built-in error correction make them more reliable than traditional barcodes. Today, QR codes are widely used in digital payments, healthcare, transportation, education, retail, and many other industries.

As smartphones and digital services continue to grow, the use of QR codes is expected to expand further. Understanding how QR codes work provides valuable insight into one of the most widely used technologies in everyday life.
