```
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-auth-argon2</artifactId>
    <version>${quarkus.version}</version>
</dependency>
```
2. Create a new `AccountService` class that will handle user account management, including password hashing and
verification:
```
@ApplicationScoped
public class AccountService {

    @Autowired
    private Argon2Service argon2Service;

    public String hashPassword(String password) {
        return argon2Service.hash(password);
    }

    public boolean verifyPassword(String password, String hashedPassword) {
        return argon2Service.verify(password, hashedPassword);
    }
}
```
3. Modify your `User` entity to include the hashed password:
```
@Entity
@Table(name = "users")
public class User {

    @Id
    private Long id;

    private String username;

    private String email;

    private String hashedPassword;

    // Getters and setters omitted for brevity
}
```
4. Modify your `UserController` to use the `AccountService` for password hashing and verification:
```
@RestController
@Path("users")
public class UserController {

    @Autowired
    private AccountService accountService;

    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        // Validate the user input
        if (user.getUsername() == null || user.getEmail() == null) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(null);
        }

        // Hash the password using the AccountService
        user.setHashedPassword(accountService.hashPassword(user.getPassword()));

        // Save the user to the database
        User savedUser = userRepository.save(user);

        return ResponseEntity.status(HttpStatus.CREATED).body(savedUser);
    }

    @GetMapping
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userRepository.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }

    @PutMapping("/{id}")
    public ResponseEntity<User> updateUser(@PathVariable Long id, @RequestBody User user) {
        // Validate the user input
        if (user.getUsername() == null || user.getEmail() == null) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(null);
        }

        // Find the existing user by ID
        User existingUser = userRepository.findById(id).orElseThrow(() -> new
ResponseStatusException(HttpStatus.NOT_FOUND));

        // Update the user's password (if provided) using the AccountService
        if (user.getPassword() != null) {
            existingUser.setHashedPassword(accountService.hashPassword(user.getPassword()));
        }

        // Save the updated user to the database
        User savedUser = userRepository.save(existingUser);

        return ResponseEntity.status(HttpStatus.OK).body(savedUser);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<User> deleteUser(@PathVariable Long id) {
        // Find the existing user by ID
        User existingUser = userRepository.findById(id).orElseThrow(() -> new
ResponseStatusException(HttpStatus.NOT_FOUND));

        // Remove the user from the database
        userRepository.delete(existingUser);

        return ResponseEntity.status(HttpStatus.OK).body(null);
    }
}
```
5. Finally, you can use the `AccountService` to handle password hashing and verification in your Quarkus
application. For example, you could use it to hash and verify the password when a user logs in or creates an
account:
```
@RestController
@Path("login")
public class LoginController {

    @Autowired
    private AccountService accountService;

    @PostMapping
    public ResponseEntity<User> login(@RequestBody User user) {
        // Validate the user input
        if (user.getUsername() == null || user.getPassword() == null) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(null);
        }

        // Hash the password using the AccountService
        user.setHashedPassword(accountService.hashPassword(user.getPassword()));

        // Find the user in the database by username and password
        User foundUser = userRepository.findByUsernameAndPassword(user.getUsername(), user.getHashedPassword());

        // If the user is found, return the user object
        if (foundUser != null) {
            return ResponseEntity.status(HttpStatus.OK).body(foundUser);
        }

        // Otherwise, return an error response
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(null);
    }
}
```
I hope this helps! Let me know if you have any further questions or concerns.

>>> another code is sha-256 use account service

Certainly! Here's an example of how you could use the `AccountService` to hash a password using SHA-256 in a
Quarkus application:
```
@RestController
@Path("account")
public class AccountController {

    @Autowired
    private AccountService accountService;

    @PostMapping
    public ResponseEntity<User> createAccount(@RequestBody User user) {
        // Validate the user input
        if (user.getUsername() == null || user.getEmail() == null || user.getPassword() == null) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(null);
        }

        // Hash the password using the AccountService
        user.setHashedPassword(accountService.hashPassword(user.getPassword(), "sha-256"));

        // Save the user to the database
        User savedUser = userRepository.save(user);

        return ResponseEntity.status(HttpStatus.CREATED).body(savedUser);
    }
}
```
In this example, the `AccountService` is used to hash the password using the SHA-256 algorithm. The
`hashPassword()` method takes two parameters: the password and the algorithm to use. In this case, we're using the
"sha-256" algorithm to generate a secure hash of the password.

The `hashedPassword` field is set to the result of the `hashPassword()` call, and the user is then saved to the
database. When the user attempts to log in, the same `hashPassword()` method can be used to verify the password by
comparing the hashed password provided by the user with the stored hashed password.

Note that this is just one possible way to implement password hashing in a Quarkus application using SHA-256.
There are many other factors to consider when securing an application, such as using HTTPS for encryption, proper
input validation, and rate limiting to prevent brute force attacks.
