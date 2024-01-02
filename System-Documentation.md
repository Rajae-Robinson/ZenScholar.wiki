# Project: ZenScholar

* Capstone project done by University of Technology, Jamaica students (2023-2024)

Collaborators: Jada Walters, Dominique Briscoe, Lashea Beaton, Rajae Robinson and Tyreque Hibbert

## Introduction

ZenScholar is a platform that supports university students struggling with depression, stress, and anxiety.

Website: https://zenscholar.onrender.com/

### Purpose
The purpose of the application is to allow for early intervention for depression in university students and provide the tools and resources to increase their self-awareness and the ability to manage the symptoms of depression, stress, and anxiety.

### Objectives
The objectives of the application are the following:
1. Cross-Platform compatibility & Offline support
2. User-friendly and modern design
3. [Web Accessibilty](https://www.w3.org/WAI/fundamentals/accessibility-intro/) for persons with disabilities


### Audience or users
- University students
- Adolescents or young adults concerned about mental health

## Technologies used
**Languages**: Javascript/Typescript, CSS, HTML

**Frameworks**: React.js, TailwindCSS

**Libraries**:
1. Vitest - Unit testing
2. Husky - Git hooks for automating quality checks in the development workflow.
3. Prettier & ESLint - formatting and linting

## System Architecture
ZenScholar follows React.js component-based architecture. This approach breaks down the user interface into reusable and modular components. 
These components encapsulate their logic and appearance, fostering code reusability, maintainability, and scalability.

> Reusable components are placed in the `components` folder, while components that render entire pages are placed in the `pages` folder.

**Typescript**

The application utilizes TypeScript in conjunction with JavaScript. TypeScript introduces static typing to the codebase, enhancing development by detecting potential errors during the development phase. This results in more robust code, better documentation through type annotations, improved code readability, and enhanced developer tooling support, ultimately leading to fewer bugs and increased productivity.

**Styling with TailwindCSS**

TailwindCSS is a utility-first CSS framework. It enables rapid UI development by providing a set of utility classes that can be directly applied in HTML. This approach facilitates quick prototyping and consistent UI design across the application. TailwindCSS offers flexibility without sacrificing maintainability, allowing for efficient customization and adherence to a consistent design system.

#### Responsive Design, PWA Support & Offline Capabilities

The website adapts to various viewports including mobile phones, tablets, desktops and laptops. Also, it supports Progressive Web Application (PWA) features, allowing users to install the website like a native app and access certain functionalities offline for a seamless experience even without an active internet connection.

Demo:

https://github.com/Rajae-Robinson/ZenScholar/assets/31189485/7c244654-2606-4b43-9a34-92cc99e18a2e



#### Semantic HTML and Accessibility

The use of [semantic HTML elements](https://www.w3schools.com/html/html5_semantic_elements.asp) within the codebase benefits users and assistive technologies by providing context and hierarchy, facilitating better comprehension and navigation of the content.

By adhering to Web Content Accessibility Guidelines (WCAG), the design and development of ZenScholar ensures features such as keyboard navigation, proper labeling of interactive elements, sufficient color contrast, and descriptive alt text for images. These practices enable users with disabilities to navigate, understand, and interact with the platform effectively, fostering an inclusive environment where everyone can access the resources and tools offered by ZenScholar to support their mental health needs.

### Testing

#### Unit Testing

Unit testing is a critical aspect of the development process as it ensures code reliability and functionality. Vitest, the chosen unit testing framework, enables developers to create and execute automated tests for individual components and functions. This practice assists in identifying and resolving issues early in the development cycle, improving code quality, and providing a safety net against regressions.

#### Static Analysis Testing

Husky, Prettier, and ESLint are integrated into the collaborative workflow to enforce code quality and prevent regressions:

- Husky: Git hooks are used to trigger automated quality checks before commits or pushes. This ensures that code adheres to defined standards, preventing code with potential issues from entering the codebase.

- Prettier & ESLint: These tools work together to enforce code formatting and style guidelines consistently. Prettier automates code formatting, while ESLint focuses on detecting and fixing potential code issues based on defined rules.



### Hosting Platform

The site is hosted by https://render.com.

## Installation and Setup
Visit [project setup documentation](https://github.com/Rajae-Robinson/ZenScholar?tab=readme-ov-file#project-setup).

## Appendix
Design Document: [Figma - ZenScholar Designs](https://www.figma.com/file/jJo4ZYFSYgGjjPVLGGqzHe/Major-Project?type=design&node-id=72%3A3&mode=design&t=RTgIBoM5WX4QPexQ-1) 
