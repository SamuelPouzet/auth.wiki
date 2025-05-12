Simple
use SamuelPouzet\Auth\Service\CredentialService

    public function logoutAction(): Response
    {
        $this->credentialService->logout();
        return $this->redirect()->toRoute('login');
    }