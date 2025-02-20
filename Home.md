Riverdam is designed to be easy to configure and use. It excels at one primary function: managing Feature Gates. The general idea is to use the Dashboard to plan your features and the API to check their status in each environment they are linked to.

Before accessing the Dashboard, the first step is to create an account. We are currently partnering with [Auth0](https://auth0.com/) to offer a safe and secure login experience. Upon your first login, your account will need to be verified. You will receive an email within a few minutes. 

_**If you don't receive it, make sure to check your spam folder.**_


## Accessing the Dashboard

Once you are logged in, you can see the list of your projects from the Dashboard. The Dashboard provides an overview of all your projects, allowing you to manage and monitor the status of feature gates across different environments. You can easily navigate through your projects and access detailed information about each feature gate, including its current status, history, and any associated configurations.

![image](https://github.com/user-attachments/assets/c5565dd7-d1b6-4244-8a7b-ad1605561268)

In addition to viewing your existing projects, you can create new ones by clicking on the "+" sign located at the top left of the Dashboard. This allows you to easily add and manage new projects, ensuring that all your feature gates are organized and accessible:

![image](https://github.com/user-attachments/assets/6dec9c1b-9f04-49a3-a623-96d4aefa3cad)


## Editing a Project

Once you have created a new project, it's time to add the *Environments*. Ideally, environments should correspond 1:1 to your deployment environments (e.g., DEV, QA, PROD, etc.). However, you can also use any other convention you prefer. This flexibility allows you to tailor the setup to your specific needs and organizational practices.

![image](https://github.com/user-attachments/assets/5d526da5-c80f-4a46-a651-e0643dee2ffd)

The next logical step is to add *Features*. Features represent the specific functionalities or capabilities you want to manage with feature gates. By defining features, you can control their availability across different environments, ensuring a smooth and controlled rollout process.

![image](https://github.com/user-attachments/assets/aff1c345-5758-427e-99ac-20a79278e0b7)

Features need to be linked to one or more environments. This linkage ensures that each feature is properly managed and controlled within the specified environments. By associating features with environments, you can easily track their status and manage their deployment across different stages of your development and production processes.

![image](https://github.com/user-attachments/assets/d89fd8a3-49f2-450a-be82-8492e73cc751)

This will allow you to toggle their status independently. Moreover, once the link is created, feature statuses can be queried through the API. This functionality provides you with the flexibility to manage and monitor the availability of features in real-time, ensuring that you can make adjustments as needed without disrupting your workflow. Beware that there could be a little delay before changes to a Feature are visible through the API.

![image](https://github.com/user-attachments/assets/c5c3e5ab-5933-41c5-9b70-1d86d43bdcd5)

## Creating Rules

On each Feature-Environment link, it is possible to create *Rules*. Rules are probably one of the most interesting functionalities of Riverdam. They allow you to define specific conditions and behaviors for your features within each environment. By setting up rules, you can control how and when features are enabled or disabled, ensuring that they behave as expected under different circumstances.

![image](https://github.com/user-attachments/assets/567e311e-eaa2-4e50-b031-4fecc63d634e)

Rules will allow you to have more granular control over when a feature is considered enabled in a specific environment. For example, you can add a rule that limits the current feature to a specific user. This level of control ensures that features are only available under the conditions you define, providing a tailored and precise management of feature availability.

## API Access

Now that you have defined all the Environment, Features and their Rules, you can create your Applications:

![image](https://github.com/user-attachments/assets/44bc8211-63df-4b9c-98c1-12a504c047aa)

Applications represent your own software projects. They will expose the read-only API key that you can use to query the status of your features. This API key allows you to integrate the feature status checks into your existing systems and workflows, providing seamless access to real-time information about your features.

![image](https://github.com/user-attachments/assets/df5a213b-458b-407d-bc02-8881f4d95838)

The complete API documentation and playground can be found on [https://api.riverdam.dev/scalar](https://api.riverdam.dev/scalar).

## Evaluating Rules

If you have added rules to a Feature, it will be required for you to populate the "context" when calling the  [Evaluation API](https://api.riverdam.dev/scalar/#tag/features/POST/api/features/{name}/{env}).

For example, suppose we've added a `user` rule like this one:

![image](https://github.com/user-attachments/assets/77d090f0-8eec-4ca6-b200-67d9ba5f7087)

All you need to do now is to pass a JSON object in the body of the POST request that matches the value you have set:

![image](https://github.com/user-attachments/assets/1042b181-4fef-4bd4-ab20-dca7106ab6d0)

This ensures that the context provided aligns with the rules you have defined for the feature, allowing the Evaluation API to accurately determine the feature's status based on the specified conditions.



