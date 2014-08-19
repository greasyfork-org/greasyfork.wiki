Greasy Fork uses [Vanilla](http://vanillaforums.org/) as its forum. While Vanilla allows plugins and Greasy Fork uses them for customizations, some changes require editing of Vanilla's files. This page will list all the changes made.

**library/core/class.controller.php** - modified so that request parameters are retained when the user goes through the sign in page - https://github.com/vanilla/vanilla/pull/1985

**library/core/class.theme.php** - modified so that both the logo and site name is output in page headers:
```php
   /**
    * Renders the banner logo, or just the banner title if the logo is not defined.
    */
   public static function Logo() {
      $Logo = C('Garden.Logo');
      if ($Logo) {
         $Logo = ltrim($Logo, '/');
         // Fix the logo path.
         if (StringBeginsWith($Logo, 'uploads/'))
            $Logo = substr($Logo, strlen('uploads/'));
      }
      $Title = C('Garden.Title', 'Title');
      #echo $Logo ? Img(Gdn_Upload::Url($Logo), array('alt' => $Title)) : $Title;
      echo $Logo ? (Img(Gdn_Upload::Url($Logo), array('alt' => $Title)) . $Title) : $Title;
   }
```