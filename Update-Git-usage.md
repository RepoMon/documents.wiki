Use https://github.com/KnpLabs/php-github-api 

* To authenticate
* To get a user's repositories
* To get files and update them
 * Create a branch https://developer.github.com/v3/git/refs/#create-a-reference
 * (also https://gist.github.com/potherca/3964930)
 * and Github\Api\GitData\References::create()
 * Get a file 
 * $fileContent = $client->api('repo')->contents()->download('timothy-r', 'rndr-twig', '/src/composer.json', 'master');
 * Change the file (eg. composer.lock) locally
 * Update the file in the remote repo
 * Github\Api\Repository::update()
 * https://developer.github.com/v3/repos/contents/#update-a-file