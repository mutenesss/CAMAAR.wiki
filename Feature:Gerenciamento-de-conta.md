## Feature: Gerenciamento de conta

**Descrição:**  
Essa feature é responsável por permitir ao usuário logar, registrar e redefinir sua senha através de seu email cadastrado.

**Status:** Em andamento

**Responsável:** João Victor Cavallin Pereira - 212008894

**Notas:**
- A redefinição de senha é possivel através de um email com token personalizado e único gerado ao iniciar o processo de redefinição;
- O token é salvo em uma 'table' chamada 'password_reset_tokens', o qual se relaciona com o user através do UserId;


# 7 cenários em Rspec foram utilizado para garantir a funcionalidade correta da redefinição de senha, sendo eles:


## Cenário 1: Visitar a Página de Redefinição de Senha

Este cenário verifica se o usuário consegue acessar a página de redefinição de senha

```ruby
scenario 'Visitar a página de redefinição de senha' do
  visit new_password_reset_path
  expect(page).to have_content('Redefinir Senha')
end
```
## Cenário 2: Redefinir Senha com Sucesso

Este cenário verifica se o usuário consegue redefinir sua senha com sucesso

```ruby
scenario 'Redefinir senha com sucesso' do
  token = user.password_reset_tokens.create
  visit edit_password_reset_path(token.token)

  fill_in 'Nova Senha', with: '654321'
  fill_in 'Confirmar Nova Senha', with: '654321'
  click_button 'Salvar Nova Senha'

  expect(page).to have_content('Senha redefinida com sucesso.')
  expect(user.reload.Senha).to eq('654321')
end
```

## Cenário 3: Tentar Redefinir Senha com Senhas Diferentes

Este cenário verifica se, ao tentar redefinir a senha com senhas que não coincidem, o sistema exibe uma mensagem de erro e não altera a senha do usuário.

```ruby
scenario 'Tentar redefinir senha com senhas diferentes' do
  token = user.password_reset_tokens.create
  visit edit_password_reset_path(token.token)

  fill_in 'Nova Senha', with: '123456'
  fill_in 'Confirmar Nova Senha', with: '654321'
  click_button 'Salvar Nova Senha'

  expect(page).to have_content('As senhas não coincidem.')
  expect(user.reload.Senha).to eq('123456')
end
```

## Cenário 4: Tentar Redefinir Senha com Token Inválido ou Expirado

Este cenário verifica se o sistema lida corretamente com um token expirado

```ruby
scenario 'Tentar redefinir senha com token inválido ou expirado' do
  token = user.password_reset_tokens.create
  token.update(expires_at: 1.day.ago) # Expira o token

  visit edit_password_reset_path(token.token)

  expect(page).to have_content('Link inválido ou expirado.')
end
```

## Cenário 5: Tentar Redefinir Senha sem Preencher os Campos Obrigatórios

Este cenário verifica se o sistema valida os campos obrigatórios

```ruby
scenario 'Tentar redefinir senha sem preencher os campos obrigatórios' do
  token = user.password_reset_tokens.create
  visit edit_password_reset_path(token.token)

  fill_in 'Nova Senha', with: ''
  fill_in 'Confirmar Nova Senha', with: ''
  click_button 'Salvar Nova Senha'

  expect(page).to have_content('Senha não pode ficar em branco.')
  expect(user.reload.Senha).not_to eq('') 
end
```

## Cenário 6: Token é Destruído Após o Uso

Este cenário verifica se o token de redefinição de senha é removido após o usuário redefinir sua senha.

```ruby
scenario 'Token é destruído após o uso' do
  token = user.password_reset_tokens.create
  visit edit_password_reset_path(token.token)

  fill_in 'Nova Senha', with: '654321'
  fill_in 'Confirmar Nova Senha', with: '654321'
  click_button 'Salvar Nova Senha'

  expect(page).to have_content('Senha redefinida com sucesso.')
  expect { token.reload }.to raise_error(ActiveRecord::RecordNotFound) # Verifica se o token foi removido
end
```

## Cenário 7: Tentar Redefinir a Senha de Outro Usuário

Este cenário verifica se, ao tentar redefinir a senha de outro usuário, o sistema garante que apenas o usuário correto tenha sua senha alterada.

```ruby
scenario 'Tentar redefinir a senha de outro usuário' do
  user2 = FactoryBot.create(:user, Matricula: '999999', Email: 'outro@example.com')
  token = user.password_reset_tokens.create

  visit edit_password_reset_path(token.token)

  # Tenta alterar a senha de outro usuário
  fill_in 'Nova Senha', with: '654321'
  fill_in 'Confirmar Nova Senha', with: '654321'
  click_button 'Salvar Nova Senha'

  expect(page).to have_content('Senha redefinida com sucesso.')
  expect(user.reload.Senha).to eq('654321') # Verifica se a senha do usuário correto foi alterada
  expect(user2.reload.Senha).not_to eq('654321') # Verifica que a senha do outro usuário não foi alterada
end
```
# 7 cenários em Rspec foram utilizado para garantir a funcionalidade correta do registro de usuário, porém ainda está em manutenção:

  ## Cenário 1: Visitar a página de registro
```ruby
  scenario 'Visitar a página de registro' do
    visit register_path
    expect(page).to have_content('Cadastro')
  end
```

  ## Cenário 2: Registrar um novo usuário com sucesso
```ruby
  scenario 'Registrar um novo usuário com sucesso' do
    visit register_path

    fill_in 'Email', with: user.Email
    click_button 'Solicitar registro'

    expect(page).to have_content('Email de confirmação enviado. Verifique sua caixa de entrada.')
    expect(ActionMailer::Base.deliveries.count).to eq(1) # Verifica se o e-mail foi enviado
  end
```

  ## Cenário 3: Tentar registrar um e-mail já cadastrado
```ruby
  scenario 'Tentar registrar um e-mail já cadastrado' do
    visit register_path

    fill_in 'Email', with: existing_user.email
    click_button 'Solicitar registro'

    expect(page).to have_content('Email já cadastrado.')
  end
```

  ## Cenário 4: Confirmar o registro com um token válido
```ruby
  scenario 'Confirmar o registro com um token válido' do
    token = SecureRandom.hex(20)
    user.update(confirmation_token: token) # Simula um token de confirmação

    visit edit_register_path(token)

    fill_in 'Nome', with: 'João Silva'
    fill_in 'Matrícula', with: '123456'
    fill_in 'Senha', with: '123456'
    fill_in 'Confirmar Senha', with: '123456'
    click_button 'Confirmar Cadastro'

    expect(page).to have_content('Cadastro concluído com sucesso!')
    expect(user.reload.confirmation_token).to be_nil # Verifica se o token foi limpo
  end
```

 ## Cenário 5: Tentar confirmar o registro com um token inválido
```ruby
  scenario 'Tentar confirmar o registro com um token inválido' do
    invalid_token = 'token_invalido'
    visit edit_register_path(invalid_token)

    expect(page).to have_content('Link inválido ou expirado.')
  end
```

  ## Cenário 6: Tentar confirmar o registro sem preencher os campos obrigatórios
```ruby
  scenario 'Tentar confirmar o registro sem preencher os campos obrigatórios' do
    token = SecureRandom.hex(20)
    user.update(confirmation_token: token) # Simula um token de confirmação

    visit edit_register_path(token)

    fill_in 'Nome', with: ''
    fill_in 'Matrícula', with: ''
    fill_in 'Senha', with: ''
    fill_in 'Confirmar Senha', with: ''
    click_button 'Confirmar Cadastro'

    expect(page).to have_content('Erro ao salvar. Verifique os dados.')
  end
```

  ## Cenário 7: Token é destruído após a confirmação do registro
```ruby
  scenario 'Token é destruído após a confirmação do registro' do
    token = SecureRandom.hex(20)
    user.update(confirmation_token: token) # Simula um token de confirmação

    visit edit_register_path(token)

    fill_in 'Nome', with: 'João Silva'
    fill_in 'Matrícula', with: '123456'
    fill_in 'Senha', with: '123456'
    fill_in 'Confirmar Senha', with: '123456'
    click_button 'Confirmar Cadastro'

    expect(page).to have_content('Cadastro concluído com sucesso!')
    expect(user.reload.confirmation_token).to be_nil # Verifica se o token foi limpo
  end
end
```
# 4 cenários em Rspec foram utilizado para garantir a funcionalidade correta do login de usuário, sendo eles:

  ## Cenário 1 - Usuário faz login com sucesso!
```ruby
  scenario 'Usuário faz login com email' do
    visit new_sigin_path
    fill_in 'Email ou Matrícula', with: user.Email
    fill_in 'Senha', with: user.Senha
    click_button 'Entrar'

    expect(page).to have_content('Logado com sucesso')
  end
```

  ##  Cenário 2 - Usuário faz login com sucesso utilizando sua matrícula
```ruby
  scenario 'Usuário faz login com matrícula' do
    visit new_sigin_path
    fill_in 'Email ou Matrícula', with: user.Matricula
    fill_in 'Senha', with: user.Senha
    click_button 'Entrar'

    expect(page).to have_content('Logado com sucesso')
  end
```

  ##  Cenário 3 - Usuário tenta o login com senha incorreta
```ruby
  scenario 'Usuário tenta fazer login com senha incorreta' do
    visit new_sigin_path
    fill_in 'Email ou Matrícula', with: user.Email
    fill_in 'Senha', with: 'senhaerrada'
    click_button 'Entrar'

    expect(page).to have_content('Senha incorreta.')
  end
```

  ## Cenário 4 - Usuário tenta fazer login sem estar registrado
```ruby
  scenario 'Usuário tenta fazer login com email/matrícula inexistente' do
    visit new_sigin_path
    fill_in 'Email ou Matrícula', with: 'naoexiste@email.com'
    fill_in 'Senha', with: 'qualquercoisa'
    click_button 'Entrar'

    expect(page).to have_content('E-mail ou matrícula não encontrados.')
  end
end
```