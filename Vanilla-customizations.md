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

**applications/vanilla/controllers/class.postcontroller.php** - modified to support users choosing their post format. This adds once change that [this commit](https://github.com/vanilla/vanilla/commit/75fd4dd9941298efbfee305188337183aa170371#diff-6efe3c9a9ea0ea6ffab6d52f4cede153R574) apparently missed in 2.1, and [one](https://github.com/vanilla/vanilla/commit/36a203d707929acf8878224fb4796640b072e6ca) that should be unnecessary in 2.1.
```php
--- applications/vanilla/controllers/class.postcontroller.php.orig	2014-09-14 21:39:28.401778948 -0500
+++ applications/vanilla/controllers/class.postcontroller.php	2014-09-14 22:13:57.945899979 -0500
@@ -624,6 +624,7 @@
                   $this->Comment->InsertPhoto = $Session->User->Photo;
                   $this->Comment->DateInserted = Gdn_Format::Date();
                   $this->Comment->Body = ArrayValue('Body', $FormValues, '');
+                  $this->Comment->Format = GetValue('Format', $FormValues, C('Garden.InputFormatter'));
                   $this->View = 'preview';
                } elseif (!$Draft) { // If the comment was not a draft
                   // If Editing a comment 
@@ -758,7 +759,6 @@
          $this->Comment = $this->DraftModel->GetID($DraftID);
       }
       
-      $this->Form->SetFormValue('Format', GetValue('Format', $this->Comment));
       $this->View = 'editcomment';
       $this->Comment($this->Comment->DiscussionID);
    }
```

**applications/vanilla/views/discussion/helper_functions.php** - fix "Sign In or Register to comment." links on discussions - https://github.com/vanilla/vanilla/pull/2092/files

**Markdown upgrade** - https://github.com/vanilla/vanilla/pull/2138

**applications/vanilla/models/class.discussionmodel.php** - add BeforeGetByUser event - https://github.com/vanilla/vanilla/pull/2195

**plugins/FileUpload/js/fileupload.js** - fix deleting of attachments - https://github.com/vanilla/addons/pull/139