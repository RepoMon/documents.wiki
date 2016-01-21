Use https://github.com/KnpLabs/php-github-api 

* To authenticate
 * $client->authenticate($token, Github\Client::AUTH_HTTP_TOKEN);
* To get a user's repositories
 * $client->api('user')->repositories($user);
* To get files and update them
 * Create a branch https://developer.github.com/v3/git/refs/#create-a-reference
 * (also https://gist.github.com/potherca/3964930)
 * and Github\Api\GitData\References::create()
 * Get (find) file(s) in the branch using search API **repo:user/repository extension:.json**
 * https://developer.github.com/v3/repos/contents/#get-contents
 * Github\Api\Repository\Contents::download()
 * $fileContent = $client->api('repo')->contents()->download($user, $repo, $file, $branch);
 * Change the file (eg. composer.lock) locally using a dependency manager
 * Update the file in the remote repo
 * Github\Api\Repository\Contents::update()
 * https://developer.github.com/v3/repos/contents/#update-a-file