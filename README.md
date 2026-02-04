# Java Web Servlet Assignments
=====================================

This project contains two Java Servlet assignments implementing basic web functionality using Tomcat server.

 Assignment 1: Login Servlet
===================================

 Requirements
 ============
- Design a login page with username and password fields
- Servlet receives username and password parameters
- If password length < 8 characters, display: "Hello <username>, your password is weak. Try a strong one."
- Otherwise, display: "Welcome <username>"

 Implementation
====================
- **LoginServlet.java**: Handles POST requests, validates password length
- **index.html**: User-friendly login form with CSS styling
- Servlet mapping in `web.xml`: `/login`

 Features
 ===========
- Responsive design with CSS styling
- Form validation (required fields)
- Password strength validation (minimum 8 characters)
- User feedback with color-coded messages

=====================================================

 Assignment 2: Send Redirect
 =============================

 Requirements
 ============
- Design a page with an input field and "Fetch" button
- Use `sendRedirect()` in the servlet
- Redirect user to Google using the input value appropriately

 Implementation
==================
- **FetchServlet.java**: Uses `HttpServletResponse.sendRedirect()` to redirect to Google search
- **fetch.html**: Search form with Google branding
- Servlet mapping in `web.xml`: `/fetch`

 Features
==============
- Google-themed UI with blue color scheme
- Input validation
- Dynamic Google search URL construction
- Clean redirect functionality using `sendRedirect()`



