## Abstract 

The rapid advancement of Large Language Models (LLMs) has significantly changed the way humans interact with computers and information systems. Models such as OpenAI’s GPT series and Google’s Gemini have demonstrated strong capabilities in natural language understanding, reasoning, and content generation. However, interacting with these models often requires complex platforms, backend services, or paid third-party tools, which can be restrictive for students, researchers, and developers who want to experiment, learn, or prototype ideas quickly.

This project, **Arpit GPT**, presents a lightweight, browser-based, local-first chat interface designed to interact with modern LLMs in a simple and extensible manner. The system is developed using **React** and **Vite**, two modern front-end technologies that enable fast development, modular design, and efficient performance. The core idea of Arpit GPT is to minimize infrastructure complexity by avoiding a dedicated backend server and instead handling chat logic, user interface rendering, and conversation persistence directly within the browser environment.

Arpit GPT allows users to communicate with Large Language Models such as **Google Gemini**, with a placeholder architecture for **OpenAI models**, through API-based interaction. Users can enter prompts in natural language and receive model-generated responses in real time. The application supports multi-chat management, where users can create, switch between, delete, and export chat sessions. All conversation data is stored locally using the browser’s **localStorage**, ensuring persistence across page reloads without requiring external databases or authentication systems.

A key feature of the system is its **settings modal**, which enables users to configure essential parameters such as API keys, selected model, and generation temperature. This allows experimentation with different response behaviors and models without modifying source code. The interface is designed with usability in mind, incorporating common chat application patterns such as a sidebar for chat navigation, a central chat area for message display, and a responsive input zone for composing messages.

The project also emphasizes **educational and experimental value**. By keeping the architecture front-end only, Arpit GPT serves as an accessible learning tool for understanding how LLM APIs are consumed, how conversational interfaces are designed, and how client-side state management works in modern web applications. While the system is not intended for production use due to security limitations—particularly the storage of API keys in localStorage—it provides a strong foundation for further extension into a secure, full-stack application.

This report documents the motivation, objectives, design decisions, system architecture, implementation details, testing, and evaluation of Arpit GPT. It also discusses limitations related to security and scalability and proposes future enhancements such as server-side API key management, streaming responses, and multi-device synchronization. Overall, Arpit GPT demonstrates a practical and minimal approach to building conversational AI interfaces and highlights important considerations when working with modern large language models.


---

## Acknowledgements 

I would like to express my sincere gratitude to all those who contributed directly or indirectly to the successful completion of this project, **Arpit GPT**. This project would not have been possible without the guidance, support, and encouragement received throughout its development.

First and foremost, I extend my heartfelt thanks to my project supervisor, **[Supervisor Name]**, whose continuous guidance, valuable suggestions, and constructive feedback played a crucial role in shaping the direction of this project. Their insights into system design, software development practices, and academic writing helped ensure that the project maintained both technical depth and academic rigor.

I am also grateful to the faculty members of the **[Course / Department]** for providing a strong theoretical foundation and practical exposure to concepts related to software engineering, web development, and emerging technologies. The knowledge gained during coursework significantly contributed to the understanding and implementation of modern front-end frameworks and API-based systems used in this project.

I would like to thank my classmates and peers for their discussions, feedback, and informal reviews during the development phase. Their suggestions helped identify usability issues, improve the user interface, and refine several features of the chat application. Collaborative learning and peer interaction played an important role in enhancing the overall quality of the project.

Special thanks are due to the open-source community and the developers behind tools and libraries such as **React**, **Vite**, and the **Google Generative AI SDK**. Their well-documented frameworks and resources made it possible to implement advanced functionality with clarity and efficiency. Online documentation, tutorials, and community forums were instrumental in resolving technical challenges encountered during development.

Finally, I express my sincere appreciation to my family for their constant support, encouragement, and patience throughout the duration of this project. Their motivation and understanding provided the confidence and focus required to complete this work successfully.



## Keywords

**Large Language Models (LLMs), Gemini, OpenAI, React, Vite, localStorage, Chat Interface, Front-end Development**

Large Language Models (LLMs) refer to advanced artificial intelligence models trained on massive datasets to understand and generate human-like text. These models form the core intelligence behind modern conversational systems such as chatbots and virtual assistants. In this project, LLMs are accessed through external APIs to provide natural language responses to user queries.

**Gemini** and **OpenAI models** represent two leading families of LLMs used for text generation and conversational tasks. Gemini, developed by Google, is integrated as the primary model in this project, while OpenAI models are supported conceptually through a placeholder architecture, allowing future extension.

**React** is a popular JavaScript library used for building user interfaces through reusable components and declarative rendering. It enables efficient state management and dynamic UI updates, which are essential for real-time chat applications. **Vite** is a modern front-end build tool that provides fast development server startup and optimized production builds, making it suitable for lightweight and scalable projects.

**localStorage** is a browser-based storage mechanism used in this project to persist chat histories and user settings locally. It allows data to remain available across browser sessions without requiring a backend database.

A **chat interface** refers to a conversational user interface that enables users to interact with a system using natural language messages. The design and usability of such interfaces play a critical role in effective human–AI interaction.

Finally, **front-end development** encompasses the technologies and practices used to design and implement the user-facing portion of web applications. This project emphasizes a front-end-first approach, highlighting how modern web technologies can be used to build functional AI-powered tools without complex backend infrastructure.



# 1. Introduction 

## 1.1 Background

In recent years, artificial intelligence has witnessed rapid growth, particularly in the field of **Natural Language Processing (NLP)**. Traditional NLP systems were rule-based or relied on limited statistical methods, which restricted their ability to understand context, ambiguity, and complex user intent. With the emergence of **Large Language Models (LLMs)**, such as GPT (Generative Pre-trained Transformer) and Google Gemini, machines have gained the ability to generate coherent, context-aware, and human-like responses across a wide range of topics.

Large Language Models are trained on vast amounts of textual data and leverage deep learning architectures, especially transformer-based neural networks. These models are capable of performing tasks such as question answering, summarization, translation, code generation, and conversational interaction without explicit task-specific programming. As a result, LLMs have become central to many modern applications, including virtual assistants, customer support chatbots, educational tools, and research aids.

Despite their power, interacting with LLMs often requires access to complex platforms, cloud-based dashboards, or full-stack applications that involve backend servers, authentication systems, and database management. For students and early-stage researchers, this complexity can act as a barrier to learning and experimentation. Many existing solutions focus on production-scale deployment rather than simplicity and transparency.

Arpit GPT is developed in this context as a **lightweight, front-end-driven conversational interface**. It provides a simplified environment in which users can directly interact with LLMs using a web browser, without the need for server-side infrastructure. By using modern front-end tools such as React and Vite, the project demonstrates how advanced AI capabilities can be accessed through minimal and efficient software design.

---

## 1.2 Motivation

The primary motivation behind the Arpit GPT project is to **reduce the barrier to experimentation with Large Language Models**. While powerful AI models are widely available through APIs, many learners struggle with setting up complete applications just to test prompts or study model behavior. This project aims to bridge that gap by offering a clean, easy-to-run interface that focuses purely on interaction and usability.

Another motivation is the growing importance of **human–AI interaction design**. The quality of a conversational AI system is not determined solely by the model’s intelligence, but also by how effectively users can communicate with it. Interface elements such as message layout, chat history navigation, regeneration options, and parameter configuration significantly influence user experience. Arpit GPT is designed to explore these interaction patterns in a practical and hands-on manner.

From an educational perspective, this project serves as a learning platform for understanding:

* How modern front-end frameworks manage state and components.
* How browser storage mechanisms can be used for persistence.
* How external AI services are integrated using API-based communication.
* How design decisions impact usability and extensibility.

Additionally, the project is motivated by the need for **local-first applications**, where user data remains on the client device rather than being stored on remote servers. This approach aligns with privacy-aware design principles and allows users to experiment freely without creating accounts or sharing data unnecessarily.

---

## 1.3 Scope of the Project

The scope of Arpit GPT is intentionally **well-defined and limited** to maintain clarity and feasibility. The project focuses on building a functional prototype rather than a production-ready system.

The key areas covered within the scope include:

* Development of a responsive, browser-based chat interface.
* Integration with Google Gemini through its official client library.
* Conceptual support for OpenAI models through a modular architecture.
* Local persistence of chat history and user settings using localStorage.
* Export and import functionality for chat sessions.
* Basic configuration of model parameters such as temperature and model name.

The project does **not** include:

* Secure server-side API key management.
* User authentication or role-based access control.
* Advanced content moderation or filtering mechanisms.
* Cloud-based storage or multi-device synchronization.
* Fine-tuning or training of language models.

By clearly defining its scope, Arpit GPT positions itself as a **learning-oriented and experimental tool**. It provides a solid foundation for understanding conversational AI interfaces while leaving room for future expansion into more secure and scalable architectures.


# 2. Problem Statement 

The rapid adoption of Large Language Models (LLMs) in various domains such as education, research, software development, and content creation has created a growing demand for tools that allow easy and flexible interaction with these models. Although powerful LLMs like OpenAI’s GPT series and Google Gemini are accessible through APIs, the process of using them effectively often involves significant technical and infrastructural challenges.

Most existing LLM-based platforms are designed for **enterprise-scale or commercial use**. They typically include complex dashboards, authentication systems, subscription management, and backend services. While these platforms are suitable for large organizations, they can be overwhelming for students, beginners, and researchers who only require a simple environment to test prompts, observe responses, or experiment with conversational behavior.

On the other hand, lightweight alternatives such as command-line tools or minimal scripts lack an intuitive user interface and do not support essential features like multi-chat management, conversation history, or configurable parameters. As a result, users are forced to repeatedly rewrite prompts, manually manage outputs, or rely on external tools to store and organize their experiments. This reduces productivity and makes systematic experimentation difficult.

Another major issue lies in the **lack of transparency and control** in many existing tools. Users often cannot easily adjust parameters such as temperature or switch between models within the same interface. This limitation restricts the ability to study how different models or configurations influence response quality, creativity, and accuracy.

Furthermore, many solutions rely on persistent server-side storage, which introduces privacy concerns and requires user accounts. For users who simply want to experiment locally, this approach may be unnecessary and undesirable. There is a clear gap between full-scale commercial platforms and minimal developer tools.

Therefore, the core problem addressed by this project can be stated as follows:

> *There is a lack of a simple, front-end-only, locally deployable chat interface that allows users to interact with modern Large Language Models, manage multiple conversations, configure model parameters, and persist chat history without relying on complex backend infrastructure.*

Arpit GPT aims to address this problem by providing a **lightweight, browser-based solution** that balances usability, flexibility, and simplicity. The project focuses on enabling direct experimentation with LLMs while minimizing setup effort and technical overhead.




---

# 3. Objectives 

The primary objective of the **Arpit GPT** project is to design and develop a lightweight, user-friendly chat application that enables effective interaction with modern Large Language Models (LLMs) through a web browser. The project is intended to serve as an educational and experimental platform rather than a full-scale commercial product. To achieve this overall goal, several specific objectives have been defined.

### 3.1 Primary Objectives

1. **To design a responsive and intuitive chat interface**
   The project aims to create a clean and responsive user interface that closely follows common chat application design patterns. The interface should be easy to understand for first-time users and efficient for repeated use, ensuring smooth human–AI interaction across different screen sizes and modern web browsers.

2. **To integrate Large Language Model APIs**
   A key objective is to enable seamless communication between the front-end application and external LLM services. The system integrates Google Gemini as the primary language model and includes a modular structure that allows future integration of OpenAI models or other LLM providers with minimal changes.

3. **To enable multi-chat management**
   The application should allow users to create, view, switch between, and delete multiple chat sessions. This objective supports systematic experimentation and comparison of prompts and model responses across different conversations.

4. **To implement local persistence of chat history**
   The project aims to store chat data and user settings locally within the browser using localStorage. This ensures that conversations persist across sessions without requiring backend databases or user authentication.

---

### 3.2 Secondary Objectives

1. **To provide configurable generation parameters**
   Users should be able to configure parameters such as model selection and temperature through a settings interface. This enables experimentation with different response styles and model behaviors.

2. **To support export and import of chat data**
   The application should allow users to export chat histories in a structured format (such as JSON) and re-import them when needed. This feature supports data portability, backup, and offline analysis.

3. **To ensure modular and extensible design**
   The project aims to follow modular design principles so that new features, models, or storage mechanisms can be added easily in the future.

4. **To serve as a learning tool**
   An important objective is to help students and developers understand front-end development, API integration, and conversational UI design through practical implementation.

---

### 3.3 Constraints and Design Goals

* The system should remain **front-end only**, avoiding backend complexity.
* The application should be easy to set up and run locally using standard development tools.
* The focus should remain on clarity, simplicity, and maintainability rather than advanced optimization.

By clearly defining these objectives, the Arpit GPT project establishes a structured development direction and measurable goals that guide its design, implementation, and evaluation.

---


# 4. Literature Review 

The literature review provides an overview of existing research, technologies, and design approaches related to conversational systems, Large Language Models (LLMs), and client-side web-based architectures. This section helps position the Arpit GPT project within the broader context of academic and industrial developments and highlights how it builds upon and differs from existing work.

---

## 4.1 Evolution of Conversational Systems

Early conversational systems were primarily **rule-based**, relying on predefined scripts and pattern matching. Examples include ELIZA and other early chatbots that simulated conversation through simple keyword detection. While these systems were useful demonstrations of human–computer interaction, they lacked true understanding and failed in complex or open-ended dialogues.

The introduction of **statistical and machine learning-based approaches** improved chatbot performance by allowing systems to learn from data. However, these models still required task-specific training and often struggled with long-term context management.

The major breakthrough came with **deep learning and transformer architectures**, particularly with models such as GPT, BERT, and later Gemini. These Large Language Models are trained on massive corpora and can generate context-aware, fluent responses across multiple domains. Research by Brown et al. (2020) demonstrated that LLMs can perform new tasks using only a few examples, highlighting their flexibility and general-purpose nature.

---

## 4.2 Large Language Models and APIs

Modern LLMs are typically accessed through **cloud-based APIs**. This approach allows users to leverage powerful models without maintaining computationally expensive infrastructure. OpenAI and Google provide APIs that abstract away model complexity and expose simple interfaces for text generation, chat completion, and embedding creation.

Several studies emphasize the importance of **prompt engineering**, which involves carefully designing input prompts to guide model behavior. Tools that allow iterative prompt testing and easy parameter adjustment are therefore valuable for both research and practical applications.

However, literature also points out concerns related to **cost, latency, and security** when using API-based LLMs. Client-side applications must manage API keys carefully, and production systems often rely on server-side proxies to mitigate risks. Arpit GPT acknowledges these concerns but prioritizes simplicity for experimental use.

---

## 4.3 Client-side vs Server-side Architectures

Most commercial LLM applications adopt a **client–server architecture**, where the front-end communicates with a backend service that manages authentication, request validation, caching, and logging. This architecture improves security and scalability but increases development complexity.

In contrast, **client-side-only applications** handle logic and storage within the browser. Research on progressive web applications (PWAs) highlights the advantages of client-side approaches, including faster iteration, offline capabilities, and reduced infrastructure costs. However, these systems face limitations in terms of security and data protection.

Arpit GPT follows a client-side-first approach, aligning with literature that advocates rapid prototyping and local experimentation environments, especially in educational contexts.

---

## 4.4 User Experience (UX) in Chat-based Applications

User experience plays a critical role in the effectiveness of conversational AI systems. Studies in human–computer interaction (HCI) emphasize that users judge AI systems not only by response quality but also by **interaction flow, transparency, and control**.

Common UX patterns identified in the literature include:

* Displaying conversation history clearly.
* Allowing users to regenerate or edit messages.
* Showing system state and configuration options.
* Supporting multiple conversations and easy navigation.

Arpit GPT incorporates these patterns through its sidebar-based navigation, settings modal, and message rendering components.

---

## 4.5 Ethical and Practical Considerations

Research highlights several ethical challenges associated with LLM-based systems, including misinformation, bias, and over-reliance on automated responses. Many authors argue for the inclusion of disclaimers, user awareness, and validation mechanisms.

While Arpit GPT does not implement advanced moderation, its documentation and design encourage responsible use and critical evaluation of model outputs.

---

## 4.6 Summary of Literature Review

The reviewed literature indicates a strong demand for tools that make LLM experimentation accessible while maintaining usability and transparency. Existing solutions either focus on production-scale deployment or lack user-friendly interfaces. Arpit GPT positions itself as a **middle-ground solution**, offering a modern chat interface with minimal infrastructure requirements.

---



# 5. System Requirements 

System requirements define what the Arpit GPT application is expected to do and the constraints under which it must operate. These requirements are divided into functional requirements, non-functional requirements, and assumptions. Clearly defining these requirements ensures that the system design and implementation remain aligned with project objectives.

---

## 5.1 Functional Requirements

Functional requirements describe the specific actions and features that the system must support.

**FR1: User Message Input**
The system shall allow users to enter text-based prompts through a message input area and submit them for processing by the selected Large Language Model.

**FR2: Model-generated Responses**
The system shall display responses generated by the LLM in the chat interface in a readable and structured format.

**FR3: Multi-chat Management**
The system shall allow users to create new chat sessions, switch between existing chats, and delete unwanted conversations.

**FR4: Chat History Persistence**
The system shall store all chat messages locally so that conversation history is preserved even after the browser is refreshed or reopened.

**FR5: Settings Configuration**
The system shall provide a settings interface where users can configure API keys, select the language model, and adjust generation parameters such as temperature.

**FR6: Export and Import Functionality**
The system shall allow users to export chat histories as structured data files and re-import them when required.

---

## 5.2 Non-functional Requirements

Non-functional requirements describe the quality attributes and constraints of the system.

**NFR1: Usability**
The user interface should be intuitive and easy to use, requiring minimal learning effort for new users.

**NFR2: Performance**
The application should provide responsive UI interactions, with delays primarily dependent on external API response times.

**NFR3: Compatibility**
The system must work correctly in modern web browsers such as Google Chrome, Mozilla Firefox, and Microsoft Edge.

**NFR4: Maintainability**
The codebase should follow modular and readable design principles, enabling easy updates and extensions.

**NFR5: Scalability (Limited)**
While the system is not intended for large-scale deployment, it should handle multiple chat sessions without significant performance degradation.

---

## 5.3 Hardware and Software Requirements

**Hardware Requirements:**

* A personal computer or laptop.
* Minimum 4 GB RAM (recommended 8 GB for development).
* Internet connection for accessing LLM APIs.

**Software Requirements:**

* Operating System: Windows, Linux, or macOS.
* Web Browser: Latest version of Chrome, Firefox, or Edge.
* Node.js (v16 or higher).
* npm or yarn package manager.

---

## 5.4 Assumptions and Constraints

**Assumptions:**

* Users will supply valid API keys for LLM access.
* Users understand that responses are generated by AI models and may contain errors.

**Constraints:**

* API keys are stored in browser localStorage, which is not secure for production use.
* The application operates entirely on the client side without backend support.

---



# 6. System Design and Architecture 

This section describes the overall design principles, architectural structure, component organization, and data flow of the **Arpit GPT** system. A clear system design ensures that the application is modular, maintainable, and easy to extend in the future.

---

## 6.1 Design Principles

The design of Arpit GPT is guided by the following principles:

1. **Simplicity**
   The system avoids unnecessary complexity by using a front-end-only architecture. This makes the application easy to understand, deploy, and modify.

2. **Modularity**
   The application is divided into independent components and utility modules. Each component has a well-defined responsibility, improving maintainability and readability.

3. **Local-first Approach**
   User data, including chat history and configuration settings, is stored locally in the browser. This reduces dependency on external services and enhances user privacy.

4. **Extensibility**
   The architecture is designed so that new models, features, or storage mechanisms can be added with minimal changes to existing code.

---

## 6.2 High-level Architecture

Arpit GPT follows a **Single Page Application (SPA)** architecture. All user interactions occur within a single browser session, and page reloads are avoided. The browser acts as the main execution environment for UI rendering, state management, data persistence, and API communication.

### Architectural Layers:

1. **Presentation Layer (UI)**
   Handles user interaction, message display, navigation, and settings configuration.

2. **Application Logic Layer**
   Manages chat state, message flow, and interaction logic.

3. **Persistence Layer**
   Uses browser localStorage to store chats and user preferences.

4. **External Service Layer**
   Communicates with LLM APIs such as Google Gemini.

---

## 6.3 Component-based Architecture

React’s component-based design is used to break the application into reusable UI units.

### Major Components:

* **App Component**
  Acts as the root component and manages global application state such as selected chat and settings.

* **Sidebar Component**
  Displays the list of chat sessions and provides controls for creating, deleting, and selecting chats.

* **ChatArea Component**
  Renders the conversation messages and handles message display logic.

* **InputZone Component**
  Provides the text input area for user prompts and the send button.

* **SettingsModal Component**
  Allows users to configure API keys, model selection, and generation parameters.

This separation ensures that changes in one component do not negatively affect others.

---

## 6.4 Data Flow and State Management

The system follows a **unidirectional data flow**, which improves predictability and debugging.

1. User inputs a message through the InputZone.
2. The message is added to the active chat state.
3. The message list is passed to the LLM utility module.
4. The API response is received and appended as an assistant message.
5. The updated chat is saved to localStorage.
6. The UI re-renders automatically to reflect changes.

State is managed using React hooks, ensuring efficient updates and synchronization with localStorage.

---

## 6.5 Data Model Design

Each chat session is represented as a structured object.

### Chat Object Structure:

* **id**: Unique identifier.
* **title**: Short description of the chat.
* **messages**: Ordered list of user and assistant messages.
* **createdAt**: Timestamp of creation.
* **updatedAt**: Timestamp of last update.

This structure supports easy serialization, export, and import.

---

## 6.6 Storage Architecture

The application uses **localStorage** as a lightweight persistence layer.

### Storage Keys:

* `arpit_gpt_chats` – Stores all chat sessions.
* `openai_api_key` – Stores the user-provided API key.
* `gemini_model` – Selected model identifier.
* `gemini_temperature` – Temperature value.

Although localStorage has size and security limitations, it is sufficient for experimental use.

---

## 6.7 Interaction with LLM APIs

The system communicates with external LLM services via HTTP-based APIs.

* Messages are converted into the required API format.
* Requests include user messages, model selection, and parameters.
* Responses are parsed and converted back into chat messages.

This interaction is handled by dedicated utility modules, keeping API logic separate from UI logic.

---

## 6.8 Sequence of Operations

### Sending a Message:

1. User submits input.
2. UI updates immediately with user message.
3. API request is sent asynchronously.
4. Assistant response is received.
5. Chat state and storage are updated.
6. UI renders the response.

This asynchronous flow ensures responsiveness even during network delays.

---



# 7. Implementation 

This section explains how the Arpit GPT system is implemented in practice. It covers the development environment, project structure, major modules, API integration, user interface implementation, and important design decisions made during development.

---

## 7.1 Development Environment

The development of Arpit GPT was carried out using modern web development tools that support fast iteration and modular coding.

### Tools and Technologies Used:

* **Programming Language:** JavaScript (ES6+)
* **Front-end Framework:** React
* **Build Tool:** Vite
* **Package Manager:** npm
* **Version Control:** Git (for code management)
* **Browser:** Google Chrome / Mozilla Firefox (for testing)

### Setup Procedure:

1. Install Node.js (version 16 or higher).
2. Clone the project repository.
3. Run `npm install` to install dependencies.
4. Run `npm run dev` to start the development server.
5. Access the application through the local development URL provided by Vite.

This environment enables fast reloads, efficient debugging, and modular development.

---

## 7.2 Project Structure

The project follows a well-organized directory structure to separate concerns clearly.

### Main Directories:

* **src/** – Contains all source code.
* **components/** – Reusable UI components.
* **hooks/** – Custom React hooks for logic reuse.
* **utils/** – API communication and helper functions.
* **styles/** – CSS and styling files.

This structure improves code readability and maintainability.

---

## 7.3 Application Entry Point

The application entry point is defined in `main.jsx`, where the React application is mounted to the browser DOM. This file initializes the root component and enables strict mode checks during development.

The `App.jsx` file acts as the central controller, managing global state such as:

* Active chat session
* Chat list
* User settings

---

## 7.4 Chat History Management

A custom hook, `useChatHistory`, is implemented to manage chat data.

### Responsibilities:

* Create new chats
* Update existing chats
* Delete chats
* Synchronize state with localStorage

By abstracting this logic into a hook, the application avoids duplication and keeps the App component clean.

---

## 7.5 LLM API Integration

### Gemini API Integration

The Gemini integration is implemented in a utility module that:

* Reads the API key from localStorage
* Formats messages according to Gemini requirements
* Sends requests to the Gemini endpoint
* Receives and parses responses

The integration is designed to be asynchronous, ensuring the UI remains responsive during API calls.

### OpenAI API Placeholder

A separate utility file defines a placeholder for OpenAI API interaction. Although not actively used in the UI, this module demonstrates how the system can be extended to support multiple providers.

---

## 7.6 User Interface Implementation

The user interface is built using React components.

### Key UI Features:

* Sidebar for chat navigation
* Chat area for message display
* Input zone with auto-resizing text area
* Settings modal for configuration

Messages are rendered using Markdown support, allowing formatted text and code blocks.

---

## 7.7 Handling User Interactions

The system supports:

* Sending messages using a button or keyboard shortcut
* Regenerating the last assistant response
* Copying message content
* Switching between chats seamlessly

Event handlers and React hooks ensure smooth interaction flow.

---

## 7.8 Error Handling

Basic error handling is implemented to manage:

* Invalid API keys
* Network failures
* Empty responses

Errors are either displayed as assistant-style messages or logged to the console for debugging.

---

## 7.9 Security Considerations in Implementation

While the system stores API keys in localStorage for simplicity, warnings are documented in the code and report regarding security risks. This design choice is intentional for educational use.

---



# 8. Testing and Evaluation

Testing and evaluation are essential to ensure that the Arpit GPT system functions correctly, meets its objectives, and provides a satisfactory user experience. Since the project is a prototype and front-end-focused application, emphasis is placed on functional testing, usability testing, and performance observation rather than large-scale automated testing.

---

## 8.1 Testing Strategy

The testing strategy adopted for Arpit GPT is primarily **manual and scenario-based**. This approach is suitable for prototype-level applications where rapid iteration and user interaction are key.

The following types of testing were performed:

* **Functional Testing** – to verify that each feature works as intended.
* **Usability Testing** – to evaluate ease of use and interface clarity.
* **Compatibility Testing** – to ensure the application runs correctly on different browsers.
* **Error Handling Testing** – to observe system behavior under failure conditions.

---

## 8.2 Test Environment

Testing was carried out in the following environment:

* Operating System: Windows 10 / Windows 11
* Browsers: Google Chrome, Mozilla Firefox
* Network: Stable broadband internet connection
* API Access: Valid Gemini API key

This environment represents a typical user setup for a web-based application.

---

## 8.3 Test Cases

### Test Case 1: Sending a Message

* **Description:** User sends a text prompt to the model.
* **Expected Result:** Assistant response is displayed and stored in chat history.
* **Actual Result:** Response displayed correctly and persisted.
* **Status:** Pass

### Test Case 2: Multi-chat Switching

* **Description:** User switches between multiple chat sessions.
* **Expected Result:** Correct chat history is loaded for each session.
* **Actual Result:** Chat histories loaded accurately.
* **Status:** Pass

### Test Case 3: Settings Update

* **Description:** User updates API key and model settings.
* **Expected Result:** New settings are applied to subsequent API calls.
* **Actual Result:** API calls reflect updated settings.
* **Status:** Pass

### Test Case 4: Export and Import

* **Description:** User exports a chat and re-imports it.
* **Expected Result:** Chat data remains intact.
* **Actual Result:** Messages and metadata preserved.
* **Status:** Pass

---

## 8.4 Usability Evaluation

Informal usability testing was conducted with a small group of users familiar with web applications. Feedback indicated that:

* The interface was easy to understand.
* Chat navigation was intuitive.
* Settings configuration was straightforward.

Minor suggestions included adding visual indicators for loading states and error messages.

---

## 8.5 Performance Evaluation

The performance of Arpit GPT was evaluated based on:

* UI responsiveness
* API response time

The front-end rendered smoothly without noticeable lag. Most delays were caused by network latency and external API response times, which are outside the control of the application.

---

## 8.6 Limitations of Testing

* Automated unit and integration tests were not implemented.
* Load testing was not performed due to the single-user nature of the application.
* Testing focused on functional correctness rather than security validation.

---



# 9. Discussion and Limitations 

This section discusses the outcomes of the Arpit GPT project, evaluates how well the objectives were met, and identifies the key limitations of the system. Such discussion is important to demonstrate critical thinking and awareness of real-world constraints.

---

## 9.1 Discussion of Results

The implementation of Arpit GPT successfully demonstrates that a **front-end-only architecture** can be used to interact effectively with modern Large Language Models. The system meets its primary objectives of enabling conversational interaction, managing multiple chats, and persisting data locally without requiring backend services.

The project highlights the effectiveness of React and Vite in building responsive and modular user interfaces. The use of component-based design and custom hooks improves code clarity and supports future extensibility. The settings modal provides users with meaningful control over model behavior, supporting experimentation with different generation parameters.

From a usability perspective, the chat interface follows familiar design patterns, making it accessible even to users with minimal technical background. The ability to export and import chat histories further enhances the practical usefulness of the application, especially for academic or experimental purposes.

---

## 9.2 Technical Limitations

Despite its successful implementation, Arpit GPT has several technical limitations:

1. **Security of API Keys**
   API keys are stored in browser localStorage, which is vulnerable to unauthorized access. This design choice makes the system unsuitable for production deployment.

2. **Lack of Backend Services**
   Without a backend, features such as authentication, role management, centralized logging, and request throttling cannot be implemented.

3. **No Real-time Streaming**
   Responses are received only after the full API call completes, which may affect user experience for long responses.

4. **Limited Error Handling**
   While basic error handling exists, advanced retry mechanisms and detailed user-facing error messages are not implemented.

---

## 9.3 Practical and Ethical Limitations

* The system does not enforce content moderation or fact-checking.
* Generated responses may contain inaccuracies or biased content.
* Users may over-rely on AI-generated outputs without verification.

These limitations emphasize the importance of responsible use and user awareness.

---

## 9.4 Summary of Limitations

Arpit GPT is best viewed as a **prototype and learning tool** rather than a production-ready system. Its limitations are largely intentional trade-offs made to prioritize simplicity, accessibility, and educational value.

---

# 10. Future Work 

While Arpit GPT successfully fulfills its objectives as a lightweight, front-end-based conversational interface, there are several opportunities for improvement and extension. This section outlines potential enhancements that could transform the project into a more secure, scalable, and feature-rich system.

---

## 10.1 Backend Integration and Security

One of the most important areas for future work is the introduction of a **server-side backend**. A backend service could securely store API keys and issue short-lived tokens to the front-end, significantly reducing security risks. This would make the system suitable for real-world deployment.

Additionally, a backend could support:

* Request validation and rate limiting
* Centralized logging and monitoring
* Cost control and usage analytics

---

## 10.2 Real-time Streaming Responses

Future versions of Arpit GPT could implement **streaming responses**, where the assistant’s message appears gradually as it is generated. This would improve perceived performance and user engagement, especially for long responses.

---

## 10.3 User Authentication and Synchronization

Adding user authentication would allow chat histories to be synchronized across devices. This would enable users to access their conversations from multiple platforms and ensure data backup.

---

## 10.4 Advanced UX Enhancements

Possible user experience improvements include:

* Loading indicators during API calls
* Message editing and branching conversations
* Search and tagging of chat history
* Theme customization (dark/light modes)

---

## 10.5 Model Expansion

The modular architecture allows for integration of additional LLM providers, such as open-source models hosted locally or on cloud platforms. Support for multimodal inputs (text and images) could further expand the system’s capabilities.

---

## 10.6 Automated Testing and CI/CD

Future work could include:

* Unit and integration tests
* Continuous integration pipelines
* Automated linting and formatting

---



# 10. Future Work 

While Arpit GPT successfully fulfills its objectives as a lightweight, front-end-based conversational interface, there are several opportunities for improvement and extension. This section outlines potential enhancements that could transform the project into a more secure, scalable, and feature-rich system.

---

## 10.1 Backend Integration and Security

One of the most important areas for future work is the introduction of a **server-side backend**. A backend service could securely store API keys and issue short-lived tokens to the front-end, significantly reducing security risks. This would make the system suitable for real-world deployment.

Additionally, a backend could support:

* Request validation and rate limiting
* Centralized logging and monitoring
* Cost control and usage analytics

---

## 10.2 Real-time Streaming Responses

Future versions of Arpit GPT could implement **streaming responses**, where the assistant’s message appears gradually as it is generated. This would improve perceived performance and user engagement, especially for long responses.

---

## 10.3 User Authentication and Synchronization

Adding user authentication would allow chat histories to be synchronized across devices. This would enable users to access their conversations from multiple platforms and ensure data backup.

---

## 10.4 Advanced UX Enhancements

Possible user experience improvements include:

* Loading indicators during API calls
* Message editing and branching conversations
* Search and tagging of chat history
* Theme customization (dark/light modes)

---

## 10.5 Model Expansion

The modular architecture allows for integration of additional LLM providers, such as open-source models hosted locally or on cloud platforms. Support for multimodal inputs (text and images) could further expand the system’s capabilities.

---

## 10.6 Automated Testing and CI/CD

Future work could include:

* Unit and integration tests
* Continuous integration pipelines
* Automated linting and formatting

---


# 11. Conclusion 

This project presented the design and implementation of **Arpit GPT**, a lightweight, browser-based conversational interface for interacting with modern Large Language Models. The primary goal of the project was to provide an accessible and easy-to-use platform for experimentation, learning, and prompt testing without the complexity of backend infrastructure.

Through the use of modern front-end technologies such as **React** and **Vite**, the project successfully demonstrates how a responsive and modular chat application can be built entirely on the client side. The system supports essential features including multi-chat management, local persistence of conversation history, configurable model parameters, and export/import functionality. These features collectively enable users to explore model behavior in a structured and organized manner.

The project also highlights important design trade-offs. By choosing a front-end-only architecture, the system prioritizes simplicity and ease of deployment but accepts limitations in security and scalability. These trade-offs are clearly documented and provide valuable learning insights into real-world software design decisions.

From an academic and educational perspective, Arpit GPT serves as a practical case study in conversational UI design, API integration, and local-first application development. It demonstrates how Large Language Models can be incorporated into web applications and how interface design significantly influences user interaction with AI systems.

In conclusion, Arpit GPT fulfills its objectives as a prototype and learning tool. While it is not intended for production use in its current form, it provides a strong foundation for future enhancement and extension. With the addition of backend services, improved security, and advanced user experience features, the project has the potential to evolve into a robust and scalable conversational AI platform.

---


# 12. References 

The following references were consulted during the design, development, and documentation of the Arpit GPT project. These sources include foundational research papers, official documentation, and well-established works in usability and software engineering.

1. Brown, T. B., Mann, B., Ryder, N., et al. (2020).
   *Language Models are Few-Shot Learners*.
   arXiv preprint arXiv:2005.14165.
   This paper introduces the GPT-3 model and demonstrates the effectiveness of large-scale language models in few-shot learning scenarios.

2. Vaswani, A., Shazeer, N., Parmar, N., et al. (2017).
   *Attention Is All You Need*.
   Advances in Neural Information Processing Systems (NeurIPS).
   This work introduces the Transformer architecture, which forms the basis of modern Large Language Models.

3. OpenAI.
   *OpenAI API Documentation*.
   Official documentation describing API usage, authentication, and best practices for interacting with OpenAI language models.

4. Google.
   *Google Generative AI (Gemini) Documentation*.
   Official documentation for using Gemini models, including SDK usage and API integration guidelines.

5. Nielsen, J. (1994).
   *Usability Engineering*.
   Academic Press.
   This book provides foundational principles for designing usable and user-friendly interfaces.

6. React Team.
   *React Documentation*.
   Official documentation describing component-based UI development, hooks, and state management.

7. Vite Team.
   *Vite Documentation*.
   Official documentation explaining modern front-end tooling, fast development servers, and optimized builds.

These references provide the theoretical background, technical guidance, and design principles that support the development of Arpit GPT.

---

# 13. Appendices

The appendices provide supplementary material that supports the main body of the project report. These sections include operational instructions, sample data, technical summaries, and a glossary of important terms used throughout the report.

---

## Appendix A: Steps to Run the Project

This appendix describes the step-by-step procedure to run the Arpit GPT application on a local machine.

1. Install **Node.js** (version 16 or higher).
2. Ensure that **npm** is installed along with Node.js.
3. Download or clone the project source code.
4. Open a terminal in the project root directory.
5. Run the following command to install dependencies:

   ```
   npm install
   ```
6. Start the development server:

   ```
   npm run dev
   ```
7. Open the browser and navigate to the local URL displayed in the terminal (usually `http://localhost:5173`).
8. Open the settings panel and enter a valid Gemini API key.
9. Start a new chat and begin interacting with the model.

---

## Appendix B: Sample Exported Chat Data

The following example demonstrates the JSON structure of an exported chat session.

```json
{
  "id": "sample-uuid",
  "title": "Physics Discussion",
  "messages": [
    {
      "role": "user",
      "content": "Explain Newton's second law of motion."
    },
    {
      "role": "assistant",
      "content": "Newton's second law states that the force acting on an object is equal to the mass of the object multiplied by its acceleration."
    }
  ],
  "createdAt": "2026-01-01T10:15:00Z",
  "updatedAt": "2026-01-01T10:16:30Z"
}
```


## Appendix C: Key Code Modules (Summary)

This appendix provides a high-level description of important code modules.

* **useChatHistory.js**
  Manages chat creation, updates, deletion, and synchronization with localStorage.

* **gemini.js**
  Handles formatting of messages and communication with the Gemini API.

* **openai.js**
  Demonstrates how OpenAI API integration can be added in the future.

* **App.jsx**
  Coordinates application state and component interaction.

---

## Appendix D: Glossary

* **LLM (Large Language Model):** A deep learning model trained on large text datasets to generate human-like language.
* **SPA (Single Page Application):** A web application that dynamically updates content without full page reloads.
* **API (Application Programming Interface):** A set of rules that allow software components to communicate.
* **localStorage:** Browser-based key-value storage for persisting data.
* **Temperature:** A parameter that controls randomness in model-generated responses.
* **Prompt Engineering:** The practice of designing inputs to guide AI model outputs.

---


