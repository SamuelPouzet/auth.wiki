Forms

We've got some forms, resolved in a formService

login :
            AuthFormInterface::class => AuthForm::class,
user :
            UserFormInterface::class => UserForm::class,
Token :
            TokenFormInterface::class => TokenForm::class,
Update User: 
            UpdateUserFormInterface::class => UpdateUserForm::class,
Password reinitialisation (asks for a mail)
            ReinitPasswordFormInterface::class => reinitPasswordForm::class,
Password change (changes password)
            ReloadPasswordFormInterface::class => ReloadPasswordForm::class,
