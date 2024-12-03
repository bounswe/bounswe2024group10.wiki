## Introduction 

### Chosen standard: W3C Web Annotation Data Model

The **W3C Web Annotation Data Model** is a robust standard developed by the World Wide Web Consortium (W3C) to enable users to annotate web content in a structured and interoperable manner. It allows users to add comments, highlights, tags, and references to specific parts of a webpage, which can then be shared, stored, and displayed across different platforms. We have undertaken the task of implementing this model into our software, creating an interface that supports user-generated annotations. This document provides an overview of our progress, our adherence to standards, and our future plans for implementation.

## Current Status

### 0. **Understanding the Standard**

After choosing this standard as a team with some advice of one of our TAs (Kutay hoca), we did some search about this standard. Accordingly, we have done a documentation linked [here](https://github.com/bounswe/bounswe2024group10/wiki/W3C-Standard-%E2%80%90-Annotation); we we have explained what the **Web Annotation Data Model** is for, its benefits, and some basics about its implementation. 

It should be emphasised that the implementation of the standard will be independent of our application, as otherwise we would violate fundamentals of a "standard".

### 1. **Implementation Plan**

- **Annotation Structure**: Each annotation will consist of the following primary fields:
  - **`id`**: Unique identifier for each annotation.
  - **`type`**: Set to `"Annotation"` to specify the data type.
  - **`body`**: The content of the annotation (e.g., text, comment, or external reference).
  - **`target`**: The specific part of the document the annotation applies to (e.g., a URL or text snippet).
  
- **Standardized Fields**: We will store annotations in JSON format, and each annotation will contain standardized fields such as:
  - **`@context`**: Defines the context in which the annotation is being made.
  - **`created` and `modified`**: Timestamps to track annotation creation and modifications.
  - **`creator`**: Information about who created the annotation.
  - **`motivation`**: Describes the purpose of the annotation (e.g., `"commenting"`, `"highlighting"`).
  
We are ensuring that all annotations follow the proper structure as defined by the W3C specification to maintain interoperability and compatibility across different systems.

### 2. **Front-End Development**

On the front-end, we have defined the following components for handling annotations:

- **User Interface (UI)**: The interface for creating, editing, and displaying annotations is under development. It will consist of:
  - An **Annotation Button** that allows users to select text and annotate it.
  - A **Sidebar or Pop-up** to display existing annotations for selected content.
  
- **JavaScript Library Integration**: We have researched and are currently evaluating a suitable JavaScript library to handle the annotation interactions. This will provide essential functionality like capturing selected text, displaying annotations, and saving data to storage.

- **Annotation Interaction**: The JavaScript functions will handle several key user actions:
  - **Capture Selected Text**: When a user selects text, we capture its position and content.
  - **Open Annotation Form**: Upon selection, an annotation form will open for users to add or edit annotations.
  - **Save Annotation**: Annotations will be saved in a structured JSON format to the back-end storage.
  - **Display Annotations**: Annotations will be retrieved and displayed dynamically on the page.

### 3. **Back-End Development**

Our back-end system will manage annotation data using the following structure:

- **Database and Storage**: We plan to store annotations in a database, leveraging JSON files for structured storage. This ensures that the annotation data remains easy to query, update, and transfer across systems.
  
- **API Endpoints**: We are developing a set of RESTful API endpoints to handle **Create**, **Read**, **Update**, and **Delete** (CRUD) operations on annotations. This will allow users to interact with annotations consistently, whether creating new ones or updating existing annotations.
  
- **Annotation Data Retrieval**: The system will dynamically load annotations associated with the content when users access a webpage. This allows for real-time updates and viewing of annotations.

## Future Plans and Implementation Roadmap

### 1. **Cross-Platform Compatibility**

To ensure that our annotation system is usable across various devices and platforms, we will focus on the following:

- **Responsive Design**: Our annotation UI will be fully responsive, ensuring proper functionality on both desktop and mobile devices.
  
- **Cross-Browser Testing**: We will perform rigorous cross-browser testing to ensure compatibility with all major browsers (Chrome, Firefox, Safari, Edge) and provide a consistent experience for users.

### 2. **Interoperability with Other Systems**

We understand the importance of **data portability** and **interoperability** with other annotation systems. As part of our future plans:

- **Exporting Annotations**: We will implement features to export annotations in various formats (such as RDF, JSON-LD) to facilitate sharing and integration with other tools or platforms.

### 3. **Testing and Debugging**

We will implement a comprehensive testing and debugging process to ensure the robustness of the annotation system:

- **Unit and Integration Tests**: Automated tests will be created for both the front-end and back-end components to verify the functionality of the annotation system.

### 4. **Security Considerations**

As part of ensuring data integrity and user privacy, we will:

- Implement **data validation** to prevent malicious input and ensure the correct format for annotations.
- Use **authentication and authorization** mechanisms to restrict access to annotations based on user roles.

## Conclusion

We have made some progress in implementing the **W3C Web Annotation Data Model** into our software. Our current focus is to first understand the fundamentals of the annotation mechanism and the standard, then to integrate front-end and back-end components while ensuring adherence to the model’s standards. Our roadmap includes ensuring interoperability with other systems, enhancing user engagement, and implementing robust security measures.

With these plans in place, we are confident that our annotation system will provide a powerful tool for content annotation and interaction on the frontend.
