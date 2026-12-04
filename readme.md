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
    - [**HTTP and HTTPS**](#http-and-https)
      - [**HTTP**](#http)
      - [**HTTPS**](#https)
    - [**URL**](#url)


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

*A web server is a software application or computer system that stores, processes, and delivers web content to clients through HTTP or HTTPS.*

*For example, When you open ```www.amazon.in``` your browser requests website resources, and web servers help deliver those resources to your browser.*

![alt text](image-9.png)

---

**Why do we need a Web Server?**

*Imagine you created a website using HTML. You have written your code, added images and created different webpages.*

*But how can people access your website over the Internet?*

*You need to make your website available through a web server or hosting service*

*A web server helps*
- *Receive browser requests*
- *Deliver HTML documents*
- *Deliver CSS files*
- *Deliver JavaScript files*
- *Deliver images and other resources*
- *Handle HTTP and HTTPS communication*

**Example:** *Suppose you create a portfolio website. When someone visits your portfolio URL, the web server delivers your website files to their browser.*

---

**How does a Web Server work?**

![alt text](image-10.png)

*Suppose a user opens ```www.example.com```*

- *The user enters the website URL in a browser*
- *The browser finds the server's IP address using DNS*
- *The browser establishes a connection with the server*
- *The browser sends an HTTP or HTTPS request*
- *The server identifies the requested resource*
- *The server sends an HTTP response*
- *The browser receives the response*
- *The browser processes the webpage resources and displays the website*

---

**Types of Web Servers**

*There are several popular web server software products*

- **Apache HTTP Server:** *An open-source web server used to serve websites and web applications*
- **Nginx:** *A web server commonly used for serving static content, reverse proxying and load balancing*
- **Microsoft IIS:** *IIS stands for Internet Information Services. It is Microsoft's web server software for Windows*
- **Node.js:** *Node.js is a JavaScript runtime not a dedicated web server product. It can be used to build HTTP servers and web applications*

*Apache, Nginx and IIS are examples of web server software. Node.js can also serve HTTP requests, but it is not itself a dedicated web server.*

---

**Types of Web Content Served**

*A web server can deliver different types of resources*

| **Resource** | **Purpose** |
| ------------ | ----------- |
| HTML | Defines webpage structure |
| CSS | Defines webpage appearance |
| JavaScript | Adds webpage functionality |
| Images | Displays visual content |
| Audio | Provides sound |
| Video | Provides video content |
| JSON | Transfers structured data |

*For example when you visit a webpage, your browser might request an HTML file, a CSS file, a JavaScript file and several images separately.*

---

**Web Server vs Application Server**

| **Web Server** | **Application Server** |
| -------------- | ---------------------- |
| Handles HTTP requests and serves web resources | Executes application logic |
| Commonly serves static files | Commonly processes business logic |
| **Example:** Nginx | **Example:** Application running on Node.js |
| Can forward requests to application servers | Can retrieve or update application data |

**Example:** *Imagine an online shopping website*
- **Web server:** *Delivers the website's HTML, CSS and images*
- **Application server:** *Processes login, shopping cart and order-related operations*
- **Database:** *Stores user and order information*

*These roles can be combined in one application or distributed across multiple systems*

![alt text](image-11.png)

---

**Web Hosting**

*Web hosting is a service that makes a website's files and resources available on the Internet using servers*

*For example, you create a portfolio website with HTML, CSS and JavaScript. You can publisj it using a hosting service.*

*Popular hosting platforms include*
- *GitHub Pages*
- *Netlify*
- *Vercel*
- *Amazon Web Services*

---

### **HTTP and HTTPS**

#### **HTTP**

*HTTP stands for Hypertext Transfer Protocol. HTTP is an application-layer protocol used for communication between a client(browser) and a web server to transfer data.*

*HTTP defines how this request and response communication happens*

*Imagine you're opening a website*
- *You enter a website address in Chrome*
- *Your broswer sends request to the server*
- *The server processes the request*
- *The server sends a response*
- *Your browser displays the webpage*

*HTTP defines how this request and response communication happens.*

---

#### **HTTPS**

*HTTPS stands for Hypertext Transfer Protocol Secure. HTTPS is a secure version of HTTP that uses TLS encryption to protect data exchanged between a client and a server.*

*Suppose you're entering your password on a website*
- *With HTTP, the communication is not encrypted by HTTP itself*
- *With HTTPS, the communication is encrypted while travelling between your browser and the server*

*This helps protect sensitive information from being read or modified during transmission*

---

**How does HTTP communication work?**

![alt text](image-12.png)

*The process*
- *Client sends an HTTP request*
- *Server receives the request*
- *Server processes it*
- *Server sends an HTTP response*
- *Browser displays the result*

**Example:** *When you visit ```https://www.example.com``` your browser requests the webpage and the server responds with the required content.*

---

**How does HTTPS work?**

![alt text](image-13.png)

*HTTPS uses TLS(Transport Layer Security) to secure communication*

- *Browser connects to the server*
- *Server provides its digital certificate*
- *Browser verifies the certificate*
- *Browser and server establish secure encryption keys*
- *They communicate using encrypted data*

*TLS is the modern security protocol. SSL is its older predecessor.*

---

**HTTP vs HTTPS**

| **HTTP** | **HTTPS** |
| -------- | --------- |
| Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Communication is not encrypted by HTTP | Communication is encrypted using TLS |
| Less secure | More secure |
| Default port: 80 | Default port: 443 |
| URL starts with ```http://``` | URL starts with ```https://``` |


---

- **Encryption:** *Converting readable data into protected data*
- **TLS:** *Protocol that secures communication*
- **Digital Certificate:** *Helps verify a website's identity*
- **Authentication:** *Verifying identity*
- **Data Integrity:** *Ensuring data has not been modified during transmission*

---

### **URL**

*URL stands for Uniform Resource Locator. A URL is the address used to locate a resource on the internet, such as a webpage, image, video or document.*

*Think of a URL as the home address of a website or a specific webpage.*

*For example ```https://www.example.com/about``` This URL helps your browser locate the About page on the website*

---

**Structure of a URL**

**URL structure:** *```https://www.example.com/products?id=25#details```*

- **Protocol / Scheme:** *```https://``` Defines the communication protocol*
- **Subdomain:** *```www``` An optional subdivision of a domain*
- **Domain name:** *```example.com``` The website's registered domain name*
- **Path:** *```/products``` Identifies a particular resource or route*
- **Query parameter:** *```?id=25``` Passes additional information to the server or application*
- **Fragment:** *```#details``` Points to a particular section of a webpage*

---

**URL components**

- **Protocol:** *The protocol specifies how the browser communicates with the server*

  **Examples:**
  - *```http://```*
  - *```https://```*

- **Domain name:** *A domain name is the human-readable name used to access a website*

  **Examples:**
  - *```google.com```*
  - *```amazon.com```*
  - *```youtube.com```*

- **Subdomain:** *A subdomain is an optional part added before the main domain*

  **Examples:**
  - *```www.google.com```*
  - *```mail.google.com```*
  - *```support.example.com```*

- **Path:** *A path identifies a particular page or resource*

  **Example:** *```https://example.com/about``` Here ```/about``` is the path*

- **Query parameters:** *Query parameters pass additional information through a URL*

  **Example:** *```https://example.com/search?category=books&price=500```*

  - *```?``` starts the query string*
  - *```category=books``` is the first parameter*
  - *```&``` separates parameters*
  - *```price=500``` is the second parameter*

- **Fragment:** *A fragment identifies a specific section within a webpage*

  **Example:** *```https://example.com/tutorial#html``` Here ```#html``` points to the section identifies by the ```html``` fragment identifier*

---

**What is the difference between URL and URI?**

- **URI:** *Uniform Resource Identifier - identifies a resource*
- **URL:** *Uniform Resource Locator - identifies a resource by specifying where it is located and how to access it*

*A URL is a type of URL*

---