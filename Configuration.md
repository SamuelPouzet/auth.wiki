Override forms

    'samuelpouzet' => [
        'form_resolver' => [
            AuthFormInterface::class => AuthForm::class,
            UserFormInterface::class => UserForm::class,
            TokenFormInterface::class => TokenForm::class,
            UpdateUserFormInterface::class => UpdateUserForm::class,
            ReinitPasswordFormInterface::class => ReinitPasswordForm::class,
            ReloadPasswordFormInterface::class => ReloadPasswordForm::class,
        ],
],