<?php
session_start();
require "vendor/autoload.php";

$auth = new Instagram\Auth([
    'client_id'     => '4be2e6fbedfc4f55abbe1faabdd2448a',
    'client_secret' => 'f396c745a0414b87953ae834c6038e32',
    'redirect_uri'  => 'http://127.0.0.1/',
    'scope'         => array( 'likes', 'comments','relationships' )
]);

if(!isset($_SESSION['instagram_token'])){
    if(!isset($_GET['code'])){
        $auth->authorize(); //demande de CODE (autorisation de l'API) result CODE en GET
        
/*
Sans le classe, directement par l'url ca donne ça :

=> https://api.instagram.com/oauth/authorize/?client_id=4be2e6fbedfc4f55abbe1faabdd2448a&redirect_uri=http://127.0.0.1/&response_type=code&scope=likes+comments+relationships

Et même là on voit que les droits ne sont pas passé 

*/


    } else {
        $access_token = $auth->getAccessToken($_GET['code']); //demande de token 
        $_SESSION['instagram_token'] = $access_token;
    }
}

$instagram = new Instagram\Instagram;
$instagram->setAccessToken( $_SESSION['instagram_token'] );
$current_user = $instagram->getCurrentUser();
$user = $instagram->getUser('260054703');
$current_user->follow($user);


/*

Le resultat de la commande de follow est :

Fatal error: Uncaught exception 'Instagram\Core\ApiException' with message 'This request requires scope=relationships, but this access token is not authorized with this scope. The user must re-authorize your application with scope=relationships to be granted write permissions.' in /var/www/vendor/php-instagram-api/php-instagram-api/Instagram/Core/Proxy.php:553 Stack trace: #0 /var/www/vendor/php-instagram-api/php-instagram-api/Instagram/Core/Proxy.php(461): Instagram\Core\Proxy->apiCall('post', 'https://api.ins...', Array) #1 /var/www/vendor/php-instagram-api/php-instagram-api/Instagram/CurrentUser.php(176): Instagram\Core\Proxy->modifyRelationship('260054703', 'follow') #2 /var/www/index2.php(28): Instagram\CurrentUser->follow(Object(Instagram\User)) #3 {main} thrown in /var/www/vendor/php-instagram-api/php-instagram-api/Instagram/Core/Proxy.php on line 553

"This request requires scope=relationships, but this access token is not authorized with this scope. The user must re-authorize your application with scope=relationships to be granted write permissions" Je n'ai donc pas les droits ... 

*/
