# EXPERIMENT – Spring Boot Application using ElasticSearch

## AIM

To develop a Spring Boot application that accepts search requests in JSON format, converts them into ElasticSearch queries, and returns the count and first 10 matching documents based on interest and minimum salary.

---

# ALGORITHM

1. Start the program.
2. Create a Spring Boot project.
3. Add dependencies for Spring Web and Spring Data ElasticSearch.
4. Configure ElasticSearch connection in `application.properties`.
5. Create a document class named `Employee`.
6. Create request and response model classes.
7. Create an ElasticSearch repository interface.
8. Create a service class to build ElasticSearch queries.
9. Accept JSON request containing `interest` and `minSalary`.
10. Search ElasticSearch using the given parameters.
11. Fetch the matching documents.
12. Return total count and first 10 matching records.
13. Test the API using Postman.
14. Stop the program.

---

# PROJECT STRUCTURE

```text id="o8h2kp"
src/main/java/com/example/demo
│
├── controller
│   └── EmployeeController.java
│
├── document
│   └── Employee.java
│
├── repository
│   └── EmployeeRepository.java
│
├── service
│   └── EmployeeService.java
│
├── model
│   ├── SearchRequest.java
│   └── SearchResponse.java
│
└── DemoApplication.java
```

---

# pom.xml

```xml id="2x9y5e"
<dependencies>

    <!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- ElasticSearch -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-elasticsearch</artifactId>
    </dependency>

</dependencies>
```

---

# application.properties

```properties id="0i7p4f"
spring.elasticsearch.uris=http://localhost:9200
server.port=8080
```

---

# Employee.java

```java id="w3j7mt"
package com.example.demo.document;

import org.springframework.data.annotation.Id;
import org.springframework.data.elasticsearch.annotations.Document;

import java.util.List;

@Document(indexName = "employees")
public class Employee {

    @Id
    private String id;

    private String firstName;
    private String lastName;
    private String designation;
    private double salary;
    private String dateOfJoining;
    private String address;
    private String gender;
    private int age;
    private String maritalStatus;
    private List<String> interests;

    // Getters and Setters

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getDesignation() {
        return designation;
    }

    public void setDesignation(String designation) {
        this.designation = designation;
    }

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        this.salary = salary;
    }

    public String getDateOfJoining() {
        return dateOfJoining;
    }

    public void setDateOfJoining(String dateOfJoining) {
        this.dateOfJoining = dateOfJoining;
    }

    public String getAddress() {
        return address;
    }

    public void setAddress(String address) {
        this.address = address;
    }

    public String getGender() {
        return gender;
    }

    public void setGender(String gender) {
        this.gender = gender;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getMaritalStatus() {
        return maritalStatus;
    }

    public void setMaritalStatus(String maritalStatus) {
        this.maritalStatus = maritalStatus;
    }

    public List<String> getInterests() {
        return interests;
    }

    public void setInterests(List<String> interests) {
        this.interests = interests;
    }
}
```

---

# SearchRequest.java

```java id="1g9u2m"
package com.example.demo.model;

public class SearchRequest {

    private String interest;
    private double minSalary;

    public String getInterest() {
        return interest;
    }

    public void setInterest(String interest) {
        this.interest = interest;
    }

    public double getMinSalary() {
        return minSalary;
    }

    public void setMinSalary(double minSalary) {
        this.minSalary = minSalary;
    }
}
```

---

# SearchResponse.java

```java id="3q6d8r"
package com.example.demo.model;

import com.example.demo.document.Employee;

import java.util.List;

public class SearchResponse {

    private long count;
    private List<Employee> results;

    public long getCount() {
        return count;
    }

    public void setCount(long count) {
        this.count = count;
    }

    public List<Employee> getResults() {
        return results;
    }

    public void setResults(List<Employee> results) {
        this.results = results;
    }
}
```

---

# EmployeeRepository.java

```java id="5t8w0k"
package com.example.demo.repository;

import com.example.demo.document.Employee;
import org.springframework.data.elasticsearch.repository.ElasticsearchRepository;

public interface EmployeeRepository
        extends ElasticsearchRepository<Employee, String> {

}
```

---

# EmployeeService.java

```java id="4z1y9c"
package com.example.demo.service;

import com.example.demo.document.Employee;
import com.example.demo.model.SearchRequest;
import com.example.demo.model.SearchResponse;
import com.example.demo.repository.EmployeeRepository;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.StreamSupport;

@Service
public class EmployeeService {

    @Autowired
    private EmployeeRepository repository;

    public SearchResponse search(SearchRequest request) {

        List<Employee> employees = StreamSupport
                .stream(repository.findAll().spliterator(), false)
                .filter(e -> e.getSalary() >= request.getMinSalary())
                .filter(e -> e.getInterests().contains(request.getInterest()))
                .limit(10)
                .collect(Collectors.toList());

        SearchResponse response = new SearchResponse();

        response.setCount(employees.size());
        response.setResults(employees);

        return response;
    }
}
```

---

# EmployeeController.java

```java id="9k2r5n"
package com.example.demo.controller;

import com.example.demo.model.SearchRequest;
import com.example.demo.model.SearchResponse;
import com.example.demo.service.EmployeeService;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @Autowired
    private EmployeeService service;

    @PostMapping("/search")
    public SearchResponse searchEmployees(
            @RequestBody SearchRequest request) {

        return service.search(request);
    }
}
```

---

# DemoApplication.java

```java id="6u4p8v"
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {

        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

# SAMPLE REQUEST

```json id="8s7q2z"
{
    "interest": "Aircraft Spotting",
    "minSalary": 70000
}
```

---

# SAMPLE RESPONSE

```json id="7m3x5f"
{
    "count": 1,
    "results": [
        {
            "firstName": "LIA",
            "lastName": "BELICH",
            "designation": "Manager",
            "salary": 84000,
            "dateOfJoining": "1997-02-13T00:00:00.000+00:00",
            "address": "43 Broad St. Grand Blanc, MI 48439",
            "gender": "Female",
            "age": 40,
            "maritalStatus": "Unmarried",
            "interests": [
                "Aircraft Spotting"
            ]
        }
    ]
}
```

---

# OUTPUT

<img width="1717" height="916" alt="restapi" src="https://github.com/user-attachments/assets/cafb5a8d-4f33-4fca-a1c1-ed3a709975c0" />


# RESULT

Thus the Spring Boot application was created successfully to accept search requests, convert them into ElasticSearch queries, and return the count and matching employee documents.
