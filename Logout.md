Simple

    public function logoutAction(): Response
    {
        $this->credentialService->logout();
        return $this->redirect()->toRoute('login');
    }