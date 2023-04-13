#### JUNIT

```java
@Controller public class UserController {
    @Autowired private UserService userService;
    
    public String getUserFullName(int userId) {
        User user = userService.getUserById(userId);
        return user.getFirstName() + " " + user.getLastName();
    }
}
  
@Service
public class MyService {
    public User getUserById(int userId) {
	return User.builder().firstName("Yash").lastName("M").build();
    }

    public int multiplyNumbers(int a, int b) {
        int sum = addNumbers(a, b);
        return a * b * sum;
    }
    private int addNumbers(int a, int b) {
        return a + b;
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

@RunWith(MockitoJUnitRunner.class)
@ExtendWith(MockitoExtension.class)
public class MyServiceTest {

    @InjectMocks  // Test Class
    private MyService myService;

    @Test
    public void testMultiplyNumbers() {
	int expected = 30;
	
        int result = myService.multiplyNumbers(2, 3);
        assertEquals(expected, result);
    }
    
    @Test
    public void testAddNumbers() throws Exception {
        int expectedSum = 5;
		
        int sum = (int) ReflectionTestUtils.invokeMethod(myService, "addNumbers", 2, 3);
        assertEquals(expectedSum, sum);
    }
}
```