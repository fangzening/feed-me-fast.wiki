## Test overview
This project will be a convenient pick up & delivery app, which is designed to help small business owners. Customers can order the thing they want on the app, while riders can pick up and deliver it to the exact address. It will be like a small-scale door dash, but targeted at more specific product. Also, the app will be deployed on smaller areas, for example, 20 to 40 blocks on Manhattan. 


## Roles

Every team member will participate in the testing phase.


## test procedure 

### scope
The test scope of this project will focus on ensuring proper functionality of source code for the front-end and back-end. Not included in the scope of this test plan are features that are identified as low-priority, as well as features that are identified as low-risk.

Tests will be prioritized based on the following criteria:
High priority user story
High-risk areas like search function, add to cart funtion
Features predicted to be most often used by end-users, login, select food, check cart.

### Unit testing
Validating that each software unit performs as expected. By adding the tests_view.py: 
setUpTestData(cls) method is marked @classmethod since its executed first when the class is executed. Within this function, we create student objects stored in a temporary test database and used throughout the test class.
test_url_exists method makes a HTTP request to the provided path and checks if the result code is successful.
test_url_accessible_by_name methods construct a URL from the given name and make a HTTP request to the created URL, then checks the status code of the request.
test_view_uses_correct_template method checks if the correct template is loaded when the specified path is visited.
test_pagination_is_correct method tests if the data returned is paginated.


### Usability testing
Validating how well a customer can use a system or web application to complete a task. We will find our friends and classmates or other volunteers from society to operate the app and ask for their feedback, also we may write an surveys for them to fill after trying the app. 

![13](https://user-images.githubusercontent.com/99690306/204928801-e47d7e66-4352-4a76-9b93-222dc4155f04.png)
![14](https://user-images.githubusercontent.com/99690306/204928817-53bcf2a5-a9a2-47ab-99c7-0b4a6d4863bd.png)
![15](https://user-images.githubusercontent.com/99690306/204928839-42c4efef-a476-43ee-b140-6d2a0f44bd92.png)

###Review sheet

By sending questionnaire to volunteer, the degree would be divided into 5 numbers. Up to now, 11 volunteers had experienced.

![12](https://user-images.githubusercontent.com/99690306/204928437-0a7d952e-e50b-4cb4-a073-3070c4cdf0f6.png)
