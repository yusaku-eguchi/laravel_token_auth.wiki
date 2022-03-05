Auth::user()でユーザー情報が取得できる仕組み


auth.phpでdriverをtokenに指定すると
（以下auth.phpの抜粋）
```
'guards' => [
        'api' => [
            'driver' => 'token', // <-ここ！
            'provider' => 'users',
            'hash' => false
    ],
```
Auth::user()の呼び出し（コントローラなどで）で Illuminate\Auth\TokenGuard クラスのuser()メソッドが呼び出される
（sessionに指定した場合はIlluminate\Auth\SessionGuard ）

以下TokenGuardのuserメソッド
```
public function user()
    {
        if (! is_null($this->user)) {
            return $this->user;
        }

        $user = null;

        $token = $this->getTokenForRequest();

        if (! empty($token)) {
            $user = $this->provider->retrieveByCredentials([
                $this->storageKey => $this->hash ? hash('sha256', $token) : $token,
            ]);
        }

        return $this->user = $user;
    }

```
上記コードの$this->providerはIlluminate\Contracts\Auth\UserProviderインターフェースのこと
UserProviderはインターフェースなので、このクラスを継承した具象クラスでretrieveByCredentialsメソッドが実装されている。
どの具象クラスを使用するかは、auth.phpの以下の部分で指定する。
```
'guards' => [
        'api' => [
            'driver' => 'token',
            'provider' => 'users',　// <-ここ！
            'hash' => false
    ],
```
ここではproviderにusersが指定されている。usersは同じくauth.phpの以下の箇所
```
'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => App\Models\IdentityProvider::class,
        ],
    ],
```
で指定されている。
この場合、driverがeloquentになっているため使用されるUserProividerインターフェースの具象クラスは
Illuminate\Auth\EloquentUserPrividerクラスが使用されることとなる。

独自のproviderを使用したい場合は、UserProviderインターフェースを具象したクラスを作成し、auth.phpで指定することで使用できる。

独自のproviderを作成した場合はAuthServiceProvideに登録する必要がある。
```
public function boot()
    {
        $this->registerPolicies();

        $this->app->make('auth')->provider(
            'user_token',
            function (Application $app, array $config) {
                return new UserTokenProvider(new UserToken($app->make('db')));
            }
        );
    }
```
上記例では、user_tokenという名前で登録している。
登録したuser_tokenを使用する場合はauth.phpを以下のように編集する
```
'guards' => [
        'api' => [
            'driver' => 'token',
            'provider' => 'user_token',　
            'hash' => false
    ],


'providers' => [
        'user_token' => [
            'driver' => 'user_token' // <- AuthServiceProviderで指定した名前
        ]
    ],
```