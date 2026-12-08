# FileDataBridge

<p align="center">
  <strong>A lightweight, extensible file processing platform for Java applications.</strong>
</p>

<p align="center">
  <a href="LICENSE">Apache License 2.0</a>
</p>

---

## English

### Introduction

**FileDataBridge** is an embedded file processing framework for Java and Spring Boot applications.

It aims to simplify file export by providing reusable data processing and file generation capabilities, allowing developers to focus on business logic rather than implementing file export from scratch.

The first development phase focuses on building a reliable and memory-efficient Excel export engine.

### Features

Planned features for Phase 1:

- [ ] Spring Boot Starter integration
- [ ] Annotation-based export declaration
- [ ] Export Data Provider API
- [ ] Excel file generation
- [ ] Pagination-based data fetching
- [ ] Streaming file writing
- [ ] Local file storage
- [ ] File download
- [ ] Basic parameter validation
- [ ] Example Spring Boot application

### Architecture

FileDataBridge follows an embedded architecture and runs inside the host Spring Boot application.

The business application provides data through the Export Data Provider API, while FileDataBridge handles pagination, data processing, Excel generation, and file delivery.

```text
+--------------------------------------+
|         Spring Boot Application      |
|                                      |
|  +--------------------------------+  |
|  |          Business Layer        |  |
|  |                                |  |
|  |      Export Data Provider      |  |
|  +---------------+----------------+  |
|                  |                   |
|  +---------------v----------------+  |
|  |          FileDataBridge        |  |
|  |                                |  |
|  |          Export Engine         |  |
|  |                                |  |
|  |  +--------------------------+  |  |
|  |  | Pagination               |  |  |  
|  |  | Data Processing          |  |  |  
|  |  | Excel Generation         |  |  |  
|  |  | File Storage             |  |  |  
|  |  +--------------------------+  |  |
|  +---------------+----------------+  |
|                  |                   |
+------------------|-------------------+
                   |
                   v
               Excel File
```

### Design Principles

- **Business Logic Separation:** Business data retrieval remains in the host application.
- **Embedded Integration:** No standalone server is required.
- **Memory Efficiency:** Pagination and streaming are used to reduce memory consumption.
- **Extensibility:** Core processing logic is designed to support future extensions.

### Technology Stack

- Java
- Spring Boot
- EasyExcel
- Maven

Exact version requirements will be documented as the implementation stabilizes.

### Getting Started

FileDataBridge is currently under development. Installation instructions and usage examples will be provided when the first usable version is available.

### License

FileDataBridge is licensed under the [Apache License 2.0](LICENSE).
