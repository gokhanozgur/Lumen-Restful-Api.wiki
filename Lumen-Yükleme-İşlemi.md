Lumen Başlangıç Rehberi

İçindekiler
Lumen Yükleme İşlemi
Proje Oluşturmak
Projeyi Çalıştırma
Uygulama Anahtarı
ENV Dosyası Konfigürasyonu
App.php Sınıf Konfigürasyonu
İşe Yarar Birşeyler
Lumen Passport
Veritabanı Göçü (Migrations)
Veri Tohumlama İşlemi(Seeding)
Ön Test
Lumen Cors Yükleme
Dingo API Yükleme
Temel Rota Tanımlamaları(Routing)
Model Deposu Oluşturma(Create Model Repository)
Model Transformatör Oluşturma(Create Transformator Model)
Kontrolcü Oluşturma(Create Controller)
Test İşlemi
KAYNAKLAR



Lumen Yükleme İşlemi

Öncelikle aşağıdaki komut ile lumen indiricisini tanımlıyoruz.

composer global require "laravel/lumen-installer"

Proje Oluşturmak

Proje oluşturma komutu çalıştırıyoruz.

composer create-project --prefer-dist laravel/lumen proje-adi

Projeyi Çalıştırma

Oluşturulan projeyi aşağıdaki komut ile çalıştırıyoruz.

php -S localhost:8000 -t public

Uygulama Anahtarı 

Lümen'i kurduktan sonra yapmanız gereken bir sonraki şey, uygulama anahtarınızı rastgele bir dizeye ayarlamaktır. Genellikle, bu dize 32 karakter uzunluğunda olmalıdır. Anahtar, .env ortam dosyasında ayarlanabilir. .Env.example dosyasını .env olarak yeniden adlandırmadıysanız, bunu şimdi yapmanız gerekir. Uygulama anahtarı ayarlanmadıysa, kullanıcı şifreli verileriniz güvenli olmaz!

	Dilersek bu işlemi herhangi bir online generator ile yapabilir ve .env dosyamızda APP_KEY değişkenine atayabiliriz. Diğer bir yolu ise aşağıdaki işlemleri takip etmektir.

	composer require maxsky/lumen-app-key-generator

	Kullanımı:

	Aşağıdaki kod satırı app/Console/Karnel sınıfına dahil edilir.

	`protected $commands = [ \Illuminate\Console\KeyGenerateCommand::class,];`

	Artık aşağıdaki komutları konsolda çalıştırabiliriz.

	php artisan key:generate
php artisan key:generate --show

ENV Dosyası Konfigürasyonu

	.env dosyasında ilgili değişkenler aşağıdakiler gibi düzenlenir.
 
`CACHE_DRIVER=array`
`QUEUE_DRIVER=sync`

App.php Sınıf Konfigürasyonu

	Lumen özelliklerinden faydalanmak için bootstrap/app.php dosyasında yorum satırına alınmış ve ihtiyacımız olan bazı kodları aktif hale getirmeliyiz.

	`$app->withFacades();`

`$app->withEloquent();`

	`$app->routeMiddleware(['auth' => App\Http\Middleware\Authenticate::class,]);`

	`$app->register(App\Providers\AppServiceProvider::class);`
`$app->register(App\Providers\AuthServiceProvider::class);`
`$app->register(App\Providers\EventServiceProvider::class);`


İşe Yarar Birşeyler

	Lumen`de bazı artisan komutları varsayılan olarak hazır gelmemektedir. Dolayısıyla ihtiyacımız olabilecek durumlarda daha rahat çalışmak için aşağıdaki kütüphane dahil edilmesi faydalı olabilir.

	composer require flipbox/lumen-generator

	Ardından bootstrap/app.php dosyasında register kodlarımızın bulunduğu alana aşağıdaki kod satırı eklenir.

`$app->register(Flipbox\LumenGenerator\LumenGeneratorServiceProvider::class);`

Lumen Passport

	Lumen`de kimlik doğrulama işlemleri için Lumen-Passport kütüphanesi kullanımı yaygındır. Aşağıdaki komutu konsolda çalıştırarak işleme başlayabiliriz.

	composer require dusterio/lumen-passport

Ardından bootstrap/app.php dosyasında register kodlarımızın bulunduğu alana aşağıdaki kod satırları eklenir.

`$app->register(Laravel\Passport\PassportServiceProvider::class);`
`$app->register(Dusterio\LumenPassport\PassportServiceProvider::class);`

	Lumen passport beraberinde birkaç veritabanı tablosu daha getirecektir, dolayısıyla aşağıdaki komut ile bu tablolarında oluşturulması sağlanır.

	php artisan migrate

	Lumen Passport için şifreleme anahtarı komutu çalıştırılır.

	php artisan passport:install

	Bu işlemlerin ardından bazı rotalar eklenmiş olacaktır. Bu rotalar aşağıdaki tabloda belirtilmiştir.


Verb
Path
NamedRoute
Controller
Action
Middleware
POST
/oauth/token


\Laravel\Passport\Http\Controllers\AccessTokenController
issueToken
-
GET
/oauth/tokens


\Laravel\Passport\Http\Controllers\AuthorizedAccessTokenController
forUser
auth
DELETE
/oauth/tokens/{token_id}


\Laravel\Passport\Http\Controllers\AuthorizedAccessTokenController
destroy
auth
POST
/oauth/token/refresh


\Laravel\Passport\Http\Controllers\TransientTokenController
refresh
auth
GET
/oauth/clients


\Laravel\Passport\Http\Controllers\ClientController
forUser
auth
POST
/oauth/clients


\Laravel\Passport\Http\Controllers\ClientController
store
auth
PUT
/oauth/clients/{client_id}


\Laravel\Passport\Http\Controllers\ClientController
update
auth
DELETE
/oauth/clients/{client_id}


\Laravel\Passport\Http\Controllers\ClientController
destroy
auth
GET
/oauth/scopes


\Laravel\Passport\Http\Controllers\ScopeController
all
auth
GET
/oauth/personal-access-tokens


\Laravel\Passport\Http\Controllers\PersonalAccessTokenController
forUser
auth
POST
/oauth/personal-access-tokens


\Laravel\Passport\Http\Controllers\PersonalAccessTokenController
store
auth
DELETE
/oauth/personal-access-tokens/{token_id}


\Laravel\Passport\Http\Controllers\PersonalAccessTokenController
destroy
auth

Lumen Passport konfigürasyon işlemine auth.php sınıfı ile devam ediyoruz. config/auth.php yolu Lumen ile varsayılan olarak gelmediği için manuel olarak kendimiz oluşturuyoruz.

`return [`
    `'defaults' => [`
        `'guard' => 'api',`
        `'passwords' => 'users',`
    `],`

    `'guards' => [`
        `'api' => [`
            `'driver' => 'passport',`
            `'provider' => 'users',`
        `],`
    `],`

    `'providers' => [`
        `'users' => [`
            `'driver' => 'eloquent',`
            `'model' => \App\User::class`
        `]`
    `]`
`];`

Yapılandırma dosyası otomatik olarak yüklenmediğinden dolayı bootstrap/app.php dosyasına aşağıdaki kod eklenir(singleton kodlarından sonra).

`$app->configure('auth');`

Daha sonra, uygulamanızın önyükleme yönteminde LumenPassport::routes yöntemini çağırmalısınız. Bu yöntem, erişim belirteçleri yayınlamak ve erişim belirteçlerini, istemcileri ve kişisel erişim belirteçlerini iptal etmek için gerekli rotaları kaydetmek için aşağıdaki kod satırı bootstrap/app.php sınıfına eklenir(register kodlarından sonra).

`\Dusterio\LumenPassport\LumenPassport::routes($this->app);`

Önemli Not: Bu aşamada php artisan migrate komutunu çalıştırdığımda aşağıdaki hata mesajı ile karşılaştım.

In app.php line 90: Using $this when not in object context.

Bu hatayı araştırdığımda aşağıdaki linkte belirttiğim issue`lar çözüm bulmamda yardımcı oldu.

https://github.com/dusterio/lumen-passport/issues/69
https://github.com/dusterio/lumen-passport/pull/80

Bu issue`ları incelediğimde app/Providers/AuthServiceProvider.php sınıfının register metoduna aşağıdaki kodu ekledim. ve bootstrap.app.php den son eklemiş olduğum satırı kaldırdım. php artisan route:list komutunu çalıştırdığımda oauth rotalarının tanımlandığını gözlemledim.

Eğer istenirse rotalara aşağıda belirtilen satır ile prefix eklenmesi mümkündür.

`\Dusterio\LumenPassport\LumenPassport::routes($this->app, ['prefix' => 'v1/oauth']);`

Son olarak kullanıcı(user) modelinin HasApiTokens kullandığından emin olun. Örn.

`class User extends Model implements AuthenticatableContract, AuthorizableContract`
`{`
    `use HasApiTokens, Authenticatable, Authorizable;`

    `/* rest of the model */`
`}`

	Kütüphanenin Ekstra özellikleri https://packagist.org/packages/dusterio/lumen-passport adresinden takip edilebilir.

Veritabanı Göçü (Migrations)

	Veritabanı varlıkları oluşturmak için code first yaklaşımı çerçevesinde, aşağıdaki adımlar izlenerek bir yapı oluşturulur. Bir migrasyon oluşturmak için konsol ekranında aşağıdaki komut çalıştırılır.

	php artisan make:migration create_tabloadi_table

	Oluşturulan migrasyon sınıfına app/database/migrations yolu izlenir. Bu sınıfın iki adet metodu mevcuttur. Bunlardan up metodu varlığı oluşturmak için, down metodu migrasyonu tazeleme veya tamamen kaldırıp yeniden oluşturma gibi komutlarda çalışır. Aşağıda bu sınıfa örnek olabilecek bir kod incelenmektedir. 

Not: Bir migrasyon(lar) php artisan migrate komutu ile çalıştırılır. Eğer bu komut sonrasında başka bir değişiklik yaptıysanız tüm migrasyonları çalıştırmak için php artisan migrate:fresh komutu çalıştırılır. Bunların dışında tüm migrasyonları çalıştırmak yerine php artisan migrate migrasyonAdi şeklinde komut çalıştırabilirsiniz.

`use Illuminate\Support\Facades\Schema;`
`use Illuminate\Database\Schema\Blueprint;`
`use Illuminate\Database\Migrations\Migration;`

`class CreateUserTable extends Migration`
`{`
   `/**`
    `* Run the migrations.`
    `*`
    `* @return void`
    `*/`
   `public function up()`
   `{`
       `Schema::create('users', function (Blueprint $table) {`
           `$table->bigIncrements('id');`
           `$table->string("first_name");`
           `$table->string("last_name");`
           `$table->string("email")->unique();`
           `$table->string("password");`
           `$table->string("city");`
           `$table->string("status");`
           `$table->nullableTimestamps();`
           `$table->softDeletes();`
       `});`
   `}`

   `/**`
    `* Reverse the migrations.`
    `*`
    `* @return void`
    `*/`
   `public function down()`
   `{`
       `Schema::dropIfExists('users');`
   `}`
`}`

Veri Tohumlama İşlemi(Seeding)

	Oluşturduğumuz migrasyonlar sayesinde artık bir veritabanı varlığına(tablolara) sahibiz. Yazılımı geliştirirken gerçeğe yakın veriler ile çalışmak veya gerekli durumlarda gerçek verilerinde hazırda bulunmasını sağlamak için veri tohumlama yani seeding işlemi yapılır. Bu işleme başlarken konsolda aşağıdaki komut çalıştırılır. Bu işlem sonrasında seeder sınıfı app/database/seeds klasörü altında incelenebilir.

php artisan make:seeder seederismiTableSeeder

Bu komutun ardından bizi uğraştırmadan rastgele veriler üretebilecek bir yapıya ihtiyacımız var. Bunu direkt olarak seeder sınıfından da yapabiliriz. Fakat bizi uğraştırmayacak daha kolay bir yöntem var, ismi Factory. Factory sınıfları bizim için belirttiğimiz koşullarda sahte veriler üretirler. Bu verileri üretmek için seeder sınıfı içerisinde metodlar yardımıyla çalıştırılırlar. Bir factory sınıfı oluşturmak için app/databases/factory klasörü içerisinde yeni bir isimFactory gibi bir php dosyası oluşturulur ve aşağıdaki örnek kod eklenir.

`$factory->define(App\User::class, function (Faker\Generator $faker) {`

   `return [`
       `'first_name'      => $faker->firstName,`
       `'last_name'      => $faker->lastName,`
       `'email'     => $faker->email,`
       `'password'  =>  \Illuminate\Support\Facades\Hash::make("pass"),`
       `'city' => $faker->city,`
       `'status' => rand(1,0)`

   `];`
`});`
	
	Sahte verilerimizi oluşturacak temel kodlarımızı yazdık şimdi ise bu kodları kullanmamızı sağlayacak kodumuzu ekleyeceğiz. Artisan komutu ile oluşturduğumuz seeder sınıfında run metoduna aşağıdaki kodu ekliyoruz.

`factory(\App\User::class,5)->create();`

	Son olarak oluşturduğumuz bu seeder yapısını çağırıp çalıştırmak gerekiyor. Bu işlem için app/database/seeds klasörü altında DatabaseSeeder.php sınıfına aşağıdaki kodu ekliyoruz.

	`$this->call(UserTableSeeder::class);`

	Böylece ilk seeder`ımızı oluşturmuş oluyoruz. Tüm veritabanı varlıklarımız için aynı yapıları oluşturarak, sahte verilerimizi oluşturabiliriz.


Ön Test

	Bu aşamaların doğru yapıldığını test etmek için postman uygulamasından yardım alabiliriz. 

URL alanında POST metodu seçilir ve adrese localhost:8000/oauth/token yazılır.
Hemen altından Body seçilir ve raw işaretlenir.
Açılan yazı alanına aşağıdaki JSON tipinde veri girilir.

	`{`
	`"grant_type"    : "password",`
	`"client_id"     : "2",`
	`"client_secret" : "zizXuF6QcgxYf76HntnLaiht6Acc4tGQ9xhgD9Uw",`
	`"username"      : "nelle.keebler@conroy.net",`
	`"password"      : "pass",`
	`"scope"         : "*"`
`}`

Herşey yolunda ise aşağıdaki gibi bir çıktı ile karşılaşılır.

`{`
    `"token_type": "Bearer",`
    `"expires_in": 31622400,`
    `"access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6IjcxYTQ2MzU2ZjRjZDI4ZjI0OGM2OGI4OTI2NzRiMmZlM2EzZWY4ZTM4NTkwZGVkMGRjYWI4MmIwMmM3YzU4ODg5YzQyZTYyOTliNjQ3ZjIxIn0.eyJhdWQiOiIyIiwianRpIjoiNzFhNDYzNTZmNGNkMjhmMjQ4YzY4Yjg5MjY3NGIyZmUzYTNlZjhlMzg1OTBkZWQwZGNhYjgyYjAyYzdjNTg4ODljNDJlNjI5OWI2NDdmMjEiLCJpYXQiOjE1NjA4NjQ2NDIsIm5iZiI6MTU2MDg2NDY0MiwiZXhwIjoxNTkyNDg3MDQyLCJzdWIiOiIyIiwic2NvcGVzIjpbIioiXX0.n4Oy7LcGVvPfmjcaqejVc-P_u5VAUYADHoyHd2W-4a1BA-4GGEnDtkybDRA4ILvyi0ISiKeqjZ4mbV0wCFBIvkLVTGOLOsElJSWKLRB9Oz5ix9jSo5ma1S6pAkA5f7Un7sC08bpA0blkTR7eTQMkdz2TXCj8npXB5-JDlkZ5ypaaMZqhBcgmFugZff1RFnE0aIuW9u2kQmDZqmHnKzfxSYAosZdEOdHLsb9YmU58TWhEStm8pDcu2_z4JtrIIKWWWsdtmu3qLjeJ7Oc4z1ZagwWb5B3ASKqQRDglVSM1KgQS8aBDm80VOPGHmzwNCYd-MagklJC-CQnYsDIYlWNNgZjDl4e9_IZkAdsCcfg8Y4JWdR-04Aj9N7SJOZzFUxJ3oij4qfkGX34RFco3YUvME4JrB6iui5OaxGs2xhu0XmGyBU5ELHsWrZeCbCySbfL-SzVKme1owD8YgQFCiXFh4OHyiPnEtLiNQQk4pXTlyYbhLAonA4ODw2VVkDhZ1cZhLTi7kcAwO49P_7UndT8wOaXUmPs9GnutwLR8i97MVbSdFSvWJUOl5bkGxwkQhazr4hZy9SqP9kH4al6h-qvk_UyrSMpOI7ZBUWSj_IRb9ro79enD94MBBFcxwZpwGIHkCXAylRimCIwNeNE7ARKDusPz08p66Tge82LMKjBT1aY",`
    `"refresh_token": "def50200d5cbf4a714eea77488ffef972d97c497708ef01f9878f280afef185bf59d6b795a594337b4aa30ee53b7a96ea5c879393d7767b45b91d3409ffe13030a7c53931b1556589f4398f0247d0e17acd2f1ca0ba250ba20a789f2db6dc5774e01cb71149ce49f6b6ddf16f4e087c66890bb64eeeb6cf21319a63c837c8ef12926ca209680e871f75201c5ffc0e89f3a8d6eca303705304dfa02c76a6771fc3104e969547b00ba4dd60260e71f98ff763fbc6e04b4993cc40ef09d69a17007521b2ab99bf382f08dc036cb287b13a4c7c2fff031cc928c5f07dfe4ac6ad8ebb8a7bfcfd2838bd5a980cb4229ecf9ad0e0e66350abc4f0a62715f2c2f7d7e44d0f5e4f83eb44d2d633a10a7d2dfccc59b14f4bff97207e9340982a877fa2e3814262cee6f5fca29c75cc542c873f02f31104d43fcb69deb2a2200daec1153375dbd4625f6e574d43ef64eaccc12a13e27e20d235ac4e48ef1692881fdbde38874d2881a"`
`}`

Lumen Cors Yükleme

Cross-Origin Resource Sharing işlemleri için aşağıdaki işlemler takip edilir.
Bu işlemleri https://packagist.org/packages/barryvdh/laravel-cors kütüphanesinden takip edebilirsiniz.

	Kütüphaneyi projeye dahil etmek için aşağıdaki komut çalıştırılır.

	composer require barryvdh/laravel-cors

	Ardından app/config klasörü altında cors.php oluşturulur ve aşağıdaki kodlar içerisine eklenir.

	`return [`
     `/*`
     `|--------------------------------------------------------------------------`
     `| Laravel CORS`
     `|--------------------------------------------------------------------------`
     `|`
     `| allowedOrigins, allowedHeaders and allowedMethods can be set to array('*')`
     `| to accept any value.`
     `|`
     `*/`
    `'supportsCredentials' => false,`
    `'allowedOrigins' => ['*'],`
    `'allowedHeaders' => ['Content-Type', 'X-Requested-With'],`
    `'allowedMethods' => ['*'], // ex: ['GET', 'POST', 'PUT',  'DELETE']`
    `'exposedHeaders' => [],`
    `'maxAge' => 0,`
`];`

	Bu işlemden sonra app/bootstrap/app.php dosyasında configure ayarlarının bulunduğu satırlarım altına aşağıdaki kod eklenir.

	`$app->configure('cors');`

	Aynı dosya içerisinde register kodlarının bulunduğu alana aşağıdaki kod eklenir.

	`$app->register(Barryvdh\Cors\ServiceProvider::class);`

	Son olarak aynı dosya içerisinde routeMiddleware metodunun içerisine aşağıdaki kod eklenir.

	`$app->routeMiddleware([`
    `// ...`
    `'cors' => \Barryvdh\Cors\HandleCors::class,`
`]);`

Dingo API Yükleme

	Dingo API yüklemek için https://github.com/dingo/api/wiki/Installation adresi takip edilebilir. Bu kütüphaneyi yazılıma dahil etmek için composer.json dosyasında require alanına aşağıdaki kod eklenir.
"dingo/api": "^2"
Ardından app/bootstrap/app.php dosyasının içerisinde register kodlarının bulunduğu satırların altına aşağıdaki kod eklenir.

`$app->register(Dingo\Api\Provider\LumenServiceProvider::class);`


Temel Rota Tanımlamaları(Routing)

	Restful API basit anlamda URL`ler üzerinden istek yapmamızı sağlayan mimariye sahiptir. Lumen`de rotalarımızı app/routes/web.php dosyası içerisinde tanımlayabiliriz. Aşağıdaki kodu belirtilen yola yazıyoruz.

`$api = app("Dingo\Api\Routing\Router");`

`$api->version("v1",function ($api){`

   `$api->group(["prefix" => "oauth"], function ($api){`

       `$api->post("token","\Laravel\Passport\Http\Controllers\AccessTokenController@issueToken");`

   `});`

   `$api->group(["namespace" => "App\Http\Controllers","middleware" => ["auth:api","cors"]],function ($api){`

       `//user get`
       `$api->get("users","UserController@show");`

   `});`

`});`

	Bu işlemi yaptıktan sonra app/User.php modelimizde aşağıdaki kodu ekleyerek modelin kullanmasını istediğimiz tabloyu belirtiyoruz.

	`protected $table = “users”;`

	Bu işlemden sonra doldurulabilir alanları belirtmek için aşağıdaki kodu yazıyoruz ve modelimizi temel anlamda hazırlamış oluyoruz.

	`protected $fillable = ['first_name','last_name', 'email','city','status'];`

Model Deposu Oluşturma(Create Model Repository)

	Bu işleme başlarken öncelikle app klasörü içerisinde Repository isminde bir klasör daha oluşturmak gerekmektedir. Ardından UserRepository.php isminde bir sınıf oluşturuyoruz ve içerisine aşağıdaki kodu yazıyoruz.

	`namespace App\Repository;`

`use App\User;`
`use Illuminate\Support\Facades\Hash;`

`class UsersRepository`
`{`

   `public function getAll(){`

       `$users = User::all();`
       `return $users;`

   `}`

   `public function getById($id){`

       `$user = User::find($id);`
       `return $user;`

   `}`

   `public function insertUser($input){`

       `$user = new User();`

       `$user->first_name = $input["first_name"];`
       `$user->last_name = $input["last_name"];`
       `$user->email = $input["email"];`
       `$user->password = Hash::make($input["password"]);`
       `$user->city = $input["city"];`
       `$user->status = $input["status"];`

       `$user->save();`

   `}`

   `public function updateUser($id){`

       `$user = User::find($id);`

       `$user->first_name = $input["first_name"];`
       `$user->last_name = $input["last_name"];`
       `$user->email = $input["email"];`
       `$user->password = Hash::make($input["password"]);`
       `$user->city = $input["city"];`
       `$user->status = $input["status"];`

       `$user->save();`


   `}`

   `public function deleteUser($id){`

       `$user = User::find($id);`
       `$user->delete();`

   `}`

`}`

Model Transformatör Oluşturma(Create Transformator Model)

	İstek yapıldığında verilerimizi belli bir formatta veya kısıtlı bir şekilde sunmak isteyebiliriz. Bu işlemi gerçekleştirmek için app klasörü altında Transformer isminde bir klasör oluşturuyoruz. Ardından bu klasörün altında UserTransformator.php isminde bir sınıf oluşturuyoruz ve aşağıdaki kodları ekliyoruz.

	`namespace App\Transformer;`

`use App\User;`
`use League\Fractal\TransformerAbstract;`

`class UserTransformer extends TransformerAbstract`
`{`

   `function transform(User $user){`

       `return[`

           `"id"            => $user->id,`
           `"first_name"    => $user->first_name,`
           `"last_name"     => $user->last_name,`
           `"email"         => $user->email,`
           `"city"          => $user->city,`
           `"status"        => $user->status,`

       `];`

   `}`

`}`

Kontrolcü Oluşturma(Create Controller)

	Oluşturduğumuz bu yapıda veri alışverişini ve istekleri karşılayacak bir yapıya ihtiyaç duyarız. Bu işlem için öncelikle aşağıdaki kod konsolda çalıştırılır.

	php artisan make:controller controllerismiController

	Bu komutun çalıştırılması ardından app/Http/Controller klasörü altında oluşturulan kontrolcüyü inceleyebiliriz. Oluşturduğumuz bu sınıfın içerisine aşağıdaki kodlar eklenir.

	`namespace App\Http\Controllers;`

`use App\Repository\UsersRepository;`
`use App\Transformer\UserTransformer;`
`use App\User;`
`use Dingo\Api\Routing\Helpers;`
`use Illuminate\Http\Request;`
`use Illuminate\Support\Facades\Hash;`
`use Laravel\Passport\Bridge\UserRepository;`

`class UserController extends Controller{`

   `// Controller sınıfında hazır response metodları var unutma!`

   `use Helpers;`

   `protected $usersRepository;`
   `protected $userTransformer;`

   `/**`
    `* UserController constructor.`
    `* @param $usersRepository`
    `* @param $userTransformer`
    `*/`
   `public function __construct(UsersRepository $usersRepository, UserTransformer $userTransformer)`
   `{`
       `$this->usersRepository = $usersRepository;`
       `$this->userTransformer = $userTransformer;`
   `}`

   `public function show(){`

       `$user = $this->usersRepository->getAll();`

       `$response = $this->response->item($user, new UserTransformer());`

       `return $response;`

   `}`


`}`

	Böylece show metoduna istek yapıldığında, belli bir cevap kalıbında veri döndüren(kullanıcılarımızı) metodu tanımlamış oluruz.

	Önemli Not: Bu işlemden sonra show metoduna istek yapılabilmesi için app/routes/web.php dosyası içerisinde ilgili alana aşağıdaki kodun eklenmesi unutulmamalıdır. 

  `$api->get("users","UserController@show");`

Bu işlemden sonra istersek  .env dosyamıza API_PREFIX=api değişkenini ekleyerek prefix tanımlaması yapabiliriz. 

Test İşlemi
Bu işlemlerden sonra postman ile servisimizin düzgün çalıştığını kontrol etmek için aşağıdaki adımları uyguluyoruz.

URL alanında POST metodu seçilir ve adrese localhost:8000/api/oauth/token yazılır.
Hemen altından Body seçilir ve raw işaretlenir.
Açılan yazı alanına aşağıdaki JSON tipinde veri girilir.

	`{`
	`"grant_type"    : "password",`
	`"client_id"     : "2",`
	`"client_secret" : "zizXuF6QcgxYf76HntnLaiht6Acc4tGQ9xhgD9Uw",`
	`"username"      : "nelle.keebler@conroy.net",`
	`"password"      : "pass",`
	`"scope"         : "*"`
`}`

Herşey yolunda ise aşağıdaki gibi bir çıktı ile karşılaşılır.

`{`
    `"token_type": "Bearer",`
    `"expires_in": 31622400,`
    `"access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6IjcxYTQ2MzU2ZjRjZDI4ZjI0OGM2OGI4OTI2NzRiMmZlM2EzZWY4ZTM4NTkwZGVkMGRjYWI4MmIwMmM3YzU4ODg5YzQyZTYyOTliNjQ3ZjIxIn0.eyJhdWQiOiIyIiwianRpIjoiNzFhNDYzNTZmNGNkMjhmMjQ4YzY4Yjg5MjY3NGIyZmUzYTNlZjhlMzg1OTBkZWQwZGNhYjgyYjAyYzdjNTg4ODljNDJlNjI5OWI2NDdmMjEiLCJpYXQiOjE1NjA4NjQ2NDIsIm5iZiI6MTU2MDg2NDY0MiwiZXhwIjoxNTkyNDg3MDQyLCJzdWIiOiIyIiwic2NvcGVzIjpbIioiXX0.n4Oy7LcGVvPfmjcaqejVc-P_u5VAUYADHoyHd2W-4a1BA-4GGEnDtkybDRA4ILvyi0ISiKeqjZ4mbV0wCFBIvkLVTGOLOsElJSWKLRB9Oz5ix9jSo5ma1S6pAkA5f7Un7sC08bpA0blkTR7eTQMkdz2TXCj8npXB5-JDlkZ5ypaaMZqhBcgmFugZff1RFnE0aIuW9u2kQmDZqmHnKzfxSYAosZdEOdHLsb9YmU58TWhEStm8pDcu2_z4JtrIIKWWWsdtmu3qLjeJ7Oc4z1ZagwWb5B3ASKqQRDglVSM1KgQS8aBDm80VOPGHmzwNCYd-MagklJC-CQnYsDIYlWNNgZjDl4e9_IZkAdsCcfg8Y4JWdR-04Aj9N7SJOZzFUxJ3oij4qfkGX34RFco3YUvME4JrB6iui5OaxGs2xhu0XmGyBU5ELHsWrZeCbCySbfL-SzVKme1owD8YgQFCiXFh4OHyiPnEtLiNQQk4pXTlyYbhLAonA4ODw2VVkDhZ1cZhLTi7kcAwO49P_7UndT8wOaXUmPs9GnutwLR8i97MVbSdFSvWJUOl5bkGxwkQhazr4hZy9SqP9kH4al6h-qvk_UyrSMpOI7ZBUWSj_IRb9ro79enD94MBBFcxwZpwGIHkCXAylRimCIwNeNE7ARKDusPz08p66Tge82LMKjBT1aY",`
    `"refresh_token": "def50200d5cbf4a714eea77488ffef972d97c497708ef01f9878f280afef185bf59d6b795a594337b4aa30ee53b7a96ea5c879393d7767b45b91d3409ffe13030a7c53931b1556589f4398f0247d0e17acd2f1ca0ba250ba20a789f2db6dc5774e01cb71149ce49f6b6ddf16f4e087c66890bb64eeeb6cf21319a63c837c8ef12926ca209680e871f75201c5ffc0e89f3a8d6eca303705304dfa02c76a6771fc3104e969547b00ba4dd60260e71f98ff763fbc6e04b4993cc40ef09d69a17007521b2ab99bf382f08dc036cb287b13a4c7c2fff031cc928c5f07dfe4ac6ad8ebb8a7bfcfd2838bd5a980cb4229ecf9ad0e0e66350abc4f0a62715f2c2f7d7e44d0f5e4f83eb44d2d633a10a7d2dfccc59b14f4bff97207e9340982a877fa2e3814262cee6f5fca29c75cc542c873f02f31104d43fcb69deb2a2200daec1153375dbd4625f6e574d43ef64eaccc12a13e27e20d235ac4e48ef1692881fdbde38874d2881a"`
`}`

URL alanında GET metodu seçilir ve adrese localhost:8000/api/users yazılır.
Hemen altında bulunan Headers sekmesine geçilir ve sağ tarafta bulunan Presets seçeneğinden Manage Presets seçilir.
Açılan pencerede Header Name ve Key alanlarına Authorization, Value kısmına ise yukarıdaki çıktıda bulunan token_type ve access_token bilgileri birleştirilerek eklenir ve istek yapılır.

	Eğer aşağıdaki gibi bir çıktı ile karşılaşılırsa işlem başarılı anlamındadır.

`{`
    `"users": [`
        `{`
            `"id": 1,`
            `"first_name": "Layla",`
            `"last_name": "Pacocha",`
            `"email": "sigmund71@pfannerstill.com",`
            `"city": "Susiemouth",`
            `"status": "0",`
            `"deleted_at": null`
        `},`
        `{`
            `"id": 2,`
            `"first_name": "Angelica",`
            `"last_name": "O'Keefe",`
            `"email": "nelle.keebler@conroy.net",`
            `"city": "Lake Flavie",`
            `"status": "0",`
            `"deleted_at": null`
        `},`
        `{`
            `"id": 3,`
            `"first_name": "Stephon",`
            `"last_name": "Lang",`
            `"email": "jerod.sauer@hotmail.com",`
            `"city": "Clairberg",`
            `"status": "1",`
            `"deleted_at": null`
        `},`
        `{`
            `"id": 4,`
            `"first_name": "Aubree",`
            `"last_name": "Rohan",`
            `"email": "abagail.hintz@gmail.com",`
            `"city": "Medhurstport",`
            `"status": "1",`
            `"deleted_at": null`
        `},`
        `{`
            `"id": 5,`
            `"first_name": "Annalise",`
            `"last_name": "Cremin",`
            `"email": "wcronin@frami.com",`
            `"city": "New Aurorefurt",`
            `"status": "0",`
            `"deleted_at": null`
        `}`
    `]`
`}`


KAYNAKLAR

https://lumen.laravel.com/docs/5.8
https://getcomposer.org/
https://packagist.org/packages/maxsky/lumen-app-key-generator
https://packagist.org/packages/flipbox/lumen-generator
https://packagist.org/packages/dusterio/lumen-passport
https://github.com/dusterio/lumen-passport/issues/69
https://github.com/dusterio/lumen-passport/pull/80
https://packagist.org/packages/barryvdh/laravel-cors
https://github.com/dingo/api/wiki/Installation
https://github.com/dingo/api/issues/1074
