# Local Development Environment
Welcome to the web team! In order to start development, you need to set up a local environment to work with. There are a few changes that need to be made to your code.

## RosterUpdate
When your database is created, it has no data in it. In order to populate it, you need to run `php artisan RosterUpdate:UpdateRoster`. However, at first, this will not work. This is because as a developer, you do not have access to the VATSIM development API. To bypass this, you need to do the following:
- Goto `Http > Controllers > Auth > LoginController.php`
- Find the `vatusaAuth()` function
- Change the top of the function to look like below:

```
protected function vatusaAuth($resourceOwner, $accessToken) {
   $client = new Client();
   $resourceOwner->data->cid = "YOUR_ACTUAL_CID_HERE";
   $resourceOwner->data->personal->email = "test@example.com";
...
}
```
- Change `"YOUR_ACTUAL_CID_HERE" to be your CID.
- Scroll down in that same function to:
```
        $userstatuscheck->fname = $res['fname'];
        $userstatuscheck->lname = $res['lname'];
        $userstatuscheck->email = $res['email'];
        $userstatuscheck->rating_id = $res['rating'];
```
and replace `$res['email']` to `$resourceOwner->data->personal->email;`

