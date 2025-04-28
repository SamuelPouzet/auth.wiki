Forms

We've got some forms 
- The login form
- The create user form
- The update user form

We can override 
Configuration : 
    'samuelpouzet' => [
        'form' => [
            'authForm' => AuthForm::class,
            'userForm' => UserForm::class,
            'updateUserForm' => UpdateUserForm::class,
        ],
    ],

Login form:
authform must implement SamuelPouzet\Auth\Interface\Form\AuthFormInterface

Create user form:
userForm must implement SamuelPouzet\Auth\Interface\Form\UserFormInterface

Update user form
updateUserForm must implement SamuelPouzet\Auth\Interface\Form\UpdateUserFormInterface