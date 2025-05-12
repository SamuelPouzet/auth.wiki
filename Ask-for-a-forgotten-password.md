As always we must have a form , this one implements SamuelPouzet\Auth\Interface\Form\ReinitPasswordFormInterface

public function reinitPasswordAction(): ViewModel
    {
        $form = $this->getForm(ReinitPasswordFormInterface::class);

        if ($this->request->isPost()) {
            $data = $this->params()->fromPost();
            $form->setData($data);
            if ($form->isValid()) {
                $formData = $form->getData();

                $user = $this
                    ->entityManager
                    ->getRepository(UserInterface::class)
                    ->findOneBy(['login' => $formData['login']]);
                $this->userService->updateToken($user);

                $this->emailService->sendReinitialisationEmail($user);
            }
        }

        return new ViewModel([
            'form' => $form,
        ]);
    }