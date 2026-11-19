```java
public class ShowInfo {
    public static void main(String[] args) {
        BackendDeveloper ahin = BackendDeveloper.builder()
                .name("ahin")
                .school("Daegu Software Meister High School")
                .techStack(List.of("Java", "Python", "Spring Boot"))
                .tools(List.of("Git", "GitHub", "Jetbrains", "VSC", "Figma", "Notion"))
                .build();
        ahin.run();
    }
}
```
