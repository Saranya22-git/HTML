Hey everybody!!!

**HTML**

# **Table of Contents**
- [**Table of Contents**](#table-of-contents)
- [**Web Development Foundations**](#web-development-foundations)
  - [**Introduction to the Web**](#introduction-to-the-web)
    - [**What is the Internet?**](#what-is-the-internet)
  - [](#)
    - [**What is the World Wide Web (WWW)?**](#what-is-the-world-wide-web-www)
    - [**What is a Website?**](#what-is-a-website)
    - [**What is a Webpage?**](#what-is-a-webpage)
    - [**What is a Web Application?**](#what-is-a-web-application)
    - [**How does a website work?**](#how-does-a-website-work)
      - [**Client**](#client)
      - [**Server**](#server)
      - [**Client-Server Architecture**](#client-server-architecture)
      - [**Request**](#request)
      - [**Response**](#response)
      - [**DNS**](#dns)
    - [**What is a Web Browser?**](#what-is-a-web-browser)
    - [**What is a Web Server?**](#what-is-a-web-server)


# **Web Development Foundations**

## **Introduction to the Web**

### **What is the Internet?**

*The Internet is a worldwide network of interconnected computers and devices that communicate with each other and share information.*

**Examples:**

- *Watching YouTube videos*
- *Sending WhatsApp messages*
- *Browsing Google*
- *Sending emails*
- *Using Instagram*
- *Attending online classes/meetings*

*All these activities use the Internet*

![alt text](Internet.jpg)
---

**How does the Internet work?**

*Suppose you open Google in your browser*

- *You open Google Chrome*
- *You enter ```www.google.com```*
- *Your browser sends a request through the Internet*
- *Google's server receives your request*
- *The server processes the request and sends information back*
- *Your browser displays the Google webpage*

![alt text](image.png)

---

### **What is the World Wide Web (WWW)?**

*The World Wide Web is a collection of interconnected webpages and websites that we access through the Internet.*

**Examples:**

- *Google*
- *Amazon*
- *Wikipedia*
- *YouTube*

*The Internet and WWW are not the same thing.*

---

### **What is a Website?**

*A website is a collection of related web pages connected together under a common domain name and accessible through the Internet.*

**Examples:**

- *Google*
- *Wikipedia*
- *Amazon*
- *YouTube*

*Consider an educational website*
- *Home*
- *About Us*
- *Courses*
- *Contact Us*
- *Login*

*Each of these can be an individual webpage. Together they form a website*

---

### **What is a Webpage?**

*A webpage is a single document on the World Wide Web that can be viewed using a web browser.*

*For example, When you open the About Us page of a college website, you are viewing one webpage.*

*A webpage can contain*
- *Text*
- *Images*
- *Videos*
- *Links*
- *Tables*
- *Forms*
- *Buttons*

---

### **What is a Web Application?**

*A web application is a software application that runs in a web browser and allows users to perform tasks or interact with data.*

**Examples:**

- *Gmail*
- *Google Docs*
- *Canva*
- *Google Sheets*

**Features of a Web Application**

- *User interaction*
- *Login and registration*
- *Data processing*
- *Saving information*
- *Updating information*
- *Searching and filtering*
- *Real-time communication*

---

**Difference between Website and Web Application?**

| **Website** | **Web Application** |
| ----------- | ------------------- |
| Primarily provides information | Primarily provides functionality |
| Often focuses on reading content | Focuses on user interaction |
| May have limited interaction | Usually has more interaction |
| **Example:** Informational website | **Example:** Gmail |
| **Example:** College information page | **Example:** Google Docs |

---

**Difference between Webpage and Website?**

| **Webpage** | **Website** |
| ----------- | ----------- |
| Single document | Collection of related pages |
| Has its own URL | Has a domain name |
| Part of a website(usually) | Contains multiple webpages |
| **Example:** About page | **Example:** College website |

---

### **How does a website work?**

#### **Client**

**What is a Client?**

*A client is a device or software application that requests services or resources from a server.*

**Example:**

- *Your laptop*
- *Your mobile phone*
- *Google Chrome*
- *Firefox*
- *Safari*

---

#### **Server**

**What is a Server?**

*A server is a computer or software system that receives requests from clients and provides the requested resources or services.*

**Example:**

- *Web servers*
- *Application servers*
- *Database servers*

![alt text](image-1.png)

---

#### **Client-Server Architecture**

**What is Client-Server Architecture?**

*Client-Server Architecture is a computing model in which clients request resources or services and servers process those requests and provide responses.*

**How does it work?**

1. *The user enters a website address*
2. *The browser sends a request*
3. *The server receives the request*
4. *The server processes the request*
5. *The server sends a response*
6. *The browser displays the webpage*

*This communication happens over a network using protocols such as HTTP or HTTPS.*

![alt text](image-2.png)

---

#### **Request**

**What is a Request?**

*A request is a message sent by a client to a server asking for a resource or service.*

**Example:** *When you open YouTube, your browser sends requests to obtain webpage content and other resources.*

**Common HTTP request methods:**

| **Method** | **Purpose** |
| ---------- | ----------- |
| GET | Retrieve information |
| POST | Submit information |
| PUT | Replace information |
| PATCH | Partially update information |
| DELETE | Delete information |

---

#### **Response**

**What is a Response?**

*A response is a message sent by a server back to a client after processing a request.*

*A response may contain:*
- *HTML documents*
- *CSS files*
- *JavaScript files*
- *Images*
- *Videos*
- *JSON data*
- *Status codes*

**Common HTTP status codes**

| **Status code** | **Meaning** |
| --------------- | ----------- |
| 200 | OK - Request successful |
| 201 | Created |
| 301 | Moved permanently |
| 400 | Bad request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |
| 500 | Internal server error |

---

#### **DNS**

**What is DNS?**

*DNS stands for Domain Name System. It translates human-readable domain names into IP addresses that computers use to identify servers on a network.*

*For example, You remember a person's name instead of remembering their phone number. Similarly you type ```www.google.com``` DNS helps your device find the corresponding IP address.*

![alt text](image-3.png)

---

**How does a Browser load a website?**

*Imagine you open ```www.example.com```*

![alt text](image-4.png)

**Step-by-step process:**
- *You enter the website URL in the browser*
- *The browser identifies the domain name*
- *DNS helps find the server's IP address*
- *The browser establishes a connection with the server*
- *The browser sends an HTTP or HTTPS request*
- *The server processes the request*
- *The server sends back an HTTP response*
- *The browser receives HTML, CSS, JavaScript and other resources*
- *The browser processes these resources and displays the webpage*

---

### **What is a Web Browser?**

*A web browser is a software application used to access, retrieve, interpret and display information available on the World Wide Web.*

**Examples:**

- *Google Chrome*
- *Mozilla Firefox*
- *Microsoft Edge*
- *Apple safari*
- *Opera*
- *Brave*

---

**What is Browser Rendering?**

*Browser rendering is the process of converting webpage resources such as HTML and CSS into a visual representation that users can see and interact with.*

*Rendering means converting website code into the webpage that appears on your screen.*

*For example*

![alt text](image-5.png) ![alt text](image-6.png)

---

**What are the main components of a Web Browser?**

*A web browser has several important components*

![alt text](image-7.png)

| **Component** | **Purpose** |
| ------------- | ----------- |
| User Interface(UI) | Displays address bar, tabs and buttons |
| Browser Engine | Coordinates between browser components |
| Rendering Engine | Displays webpage content |
| JavaScript Engine | Executes JavaScript code |
| Networking | Handles network communication | 
| UI Backend | Draws interface elements using system capabilities |
| Data Storage | Stores browser data such as cookies and cached resources |

**Rendering Engine:** *It processes HTML and CSS and displays the webpage*

**JavaScript Engine:** *It executes JavaScript code to make webpages interactive*

**Examples of JavaScript Engines include:**
- *V8 - Used by Chrome and other Chromium-based browsers*
- *SpiderMonkey - Used by Firefox*
- *JavaScriptCore - Used by Safari*

---

**What is the difference between a Browser and a Serach Engine?**

| **Web Browser** | **Search Engine** |
| --------------- | ----------------- |
| Software application | Web-based service |
| Used to access websites | Used to find information |
| Installed or available as an application | Accessed through a browser |
| **Example:** Chrome | **Example:** Google Search |
| **Example:** Firefox | **Example:** Bing |

*Google Chrome and Google Search are not the same thing*

![alt text](image-8.png)

---

### **What is a Web Server?**

**



