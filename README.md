# DevOps Conception Class
- Student: [CHIN LEEFONG]

## Lesson 2: My CI/CD pipeline
- Project: [Flutter app + Laravel API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design
Code -> Test -> Build -> Release -> Deploy
1. Code: 
    -Action: Build the username/password input form in Flutter and create the POST
    /api/login validation endpoint in Laravel. -Person (Owner): Developer
    -Output: Committed source code
2. Test: 
    -Action: Test login with valid credentials (returns auth token) and invalid credentials
    (returns 401 error).
    -Person: Developer / Tester
    -Output: Test results
    -Failure Path (Arrow back to 1): Fail: Fix incorrect password validation or API token bug and retest. -Success Path (Arrow forward to 3): Pass
3. Build: 
    -Action: Tag version v1.0 in Git and build the Flutter APK.
    -Person: Developer
    -Output: Tagged code + APK
    Feedback Loop (Arrow back to 1): Feedback: "Add a 'Show Password' toggle icon and remember username. Improve the Flutter login
    screen.
4. Release: 
    -Action: Deploy the Laravel login API to staging and install the APK on a test phone.
    -Person: Operations / Tester
    -Output: Running test app
5. Deploy: 
    -Action: Try logging in on the device and
    report usability issues.
    -Person: Tester / Developer
    -Output: Improvement issue
### Controls
On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
