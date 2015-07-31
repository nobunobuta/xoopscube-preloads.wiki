> <?php
> class RewriteURL extends XCube_ActionFilter
> {
> 	function preFilter()
>     {
>     	$GLOBALS['sysutil_rewrite_abs_offset'] = preg_replace('/https?:\/\/'.$_SERVER["HTTP_HOST"].'/','',XOOPS_URL);
>         $sysutil_rewrite_prefix = '('.preg_quote(XOOPS_URL,'/').'|"'.$GLOBALS['sysutil_rewrite_abs_offset'].'|\''.$GLOBALS['sysutil_rewrite_abs_offset'].')';

>     	$GLOBALS['sysutil_rewrite_rules_from'] = array(
> 		'/modules/tinycontent/pages/tc_2.html',
> 		'/modules/tinycontent/pages/tc_3.html',
> 		'/modules/tinycontent/pages/tc_1.html',
> 		'/modules/tinycontent/pages/tc_15.html',
> 		'/modules/tinycontent/',
> 		'/modules/wordpress/',
> 		'/modules/pukiwiki/',
> 		'/modules/myalbum/',
> 		'/modules/formmail/?id_form=1',
> 		'/modules/formmail/?id_form=2',
> 		'/modules/formmail/?id_form=3',
> 		'/modules/formmail/?id_form=4',
> 		'/modules/formmail/?id_form=5',
> 		'/modules/formmail/?id_form=6',
> 		'/xoops.css',
> 		'/include/xoops.js',
> 		'/modules/BopComments/backend.php',
> 		'/modules/BonDance/index.php',
> 		'/modules/BonDance/',
>     	);
>     	$GLOBALS['sysutil_rewrite_rules_to'] = array(
> 		'/info/profile.html',
> 		'/info/works.html',
> 		'/info/lesson.html',
> 		'/topics/index.html',
> 		'/info/',
> 		'/diary/',
> 		'/contents/',
> 		'/gallery/',
> 		'/contact_form1.html',
> 		'/contact_form2.html',
> 		'/contact_form3.html',
> 		'/contact_form4.html',
> 		'/contact_form5.html',
> 		'/contact_form6.html',
> 		'/main.css',
> 		'/include/main.js',
> 		'/index.rss',
> 		'/EbisuBonOdori.html',
> 		'/EbisuBonOdori.html',
>     	);

>     	$GLOBALS['sysutil_rewrite_special_from'] = array(
> //            '/'.$sysutil_rewrite_prefix.'\/modules\/bulletin\/article.php\?storyid\=([0-9]+)/',
> //            '/'.$sysutil_rewrite_prefix.'\/modules\/bulletin\/index.php\?storytopic\=([0-9]+)/',
> //            '/'.$sysutil_rewrite_prefix.'\/modules\/bulletin\/archive.php\?year\=([0-9]+)(&amp\;|\&)month=([0-9]+)/e',
>       );

>     	$GLOBALS['sysutil_rewrite_special_to'] = array(
> //    	    '\1/whatsnew/news\2.html',
> //    	    '\1/whatsnew/category\2.html',
> //    	    '"\1/whatsnew/archive".sprintf("%04d%02d",\2,\4).".html"',
>         );

>         $cur_dir = str_replace($GLOBALS['sysutil_rewrite_abs_offset'],'',dirname($_SERVER['REQUEST_URI']));
>         if ($cur_dir == '/modules/bulletin' || $cur_dir == '/whatsnew') {
>             $GLOBALS['sysutil_rewrite_special_from'] = array_merge($GLOBALS['sysutil_rewrite_special_from'], array(
>                 '/("|\'|\.\/)article.php\?storyid\=([0-9]+)/',
>                 '/("|\'|\.\/)index.php\?storytopic\=([0-9]+)/',
>                 '/archive.php\?year\=([0-9]+)(&amp\;|\&)month=([0-9]+)/e'
>             ));
>             $GLOBALS['sysutil_rewrite_special_to'] = array_merge($GLOBALS['sysutil_rewrite_special_to'], array(
>                 '\1news\2.html',
>         	    '\1category\2.html',
>         	    '"\1archive".sprintf("%04d%02d",\2,\4).".html"',
>             ));
>         } else if (preg_match('!(/modules/pukiwiki|/documents)(/.*)?!',$cur_dir)) {
>             $GLOBALS['sysutil_rewrite_special_from'] = array_merge($GLOBALS['sysutil_rewrite_special_from'], array(
>                 '/("|\'|\.\/)(attach|skin|face|image|plugin_data)\//',
>             ));
>             $GLOBALS['sysutil_rewrite_special_to'] = array_merge($GLOBALS['sysutil_rewrite_special_to'], array(
>                 XOOPS_URL.'/documents/\2/',
>             ));
>         }

> //    echo sysutil_url_rewrite('"'.$_SERVER['REQUEST_URI'].'"');
>     	if (empty($_SERVER['REDIRECT_URL']) || ($_SERVER['REDIRECT_URL'] == preg_replace('/([^\?]*)\?.*/','\1',$_SERVER['REQUEST_URI']))) {
>     		if (empty($_SERVER['REDIRECT_REDIRECT_STATUS'])) {
>     			if (($_changer_url=sysutil_url_rewrite('"'.$_SERVER['REQUEST_URI'].'"')) != '"'.$_SERVER['REQUEST_URI'].'"' && $_SERVER['REQUEST_METHOD']!='POST') {
>     				//if request url is old url redirect to new
> //    				echo str_replace('"','',$_changer_url);
>     				if ($_changer_url != $_SERVER['REQUEST_URI'] && empty($_GET['xoops_block'])) {
>     				    header('Location: ' . str_replace('"','',$_changer_url));
>     				}
>     			}
>     		}
>     	}
>     	$_SERVER['REQUEST_URI'] = str_replace( $GLOBALS['sysutil_rewrite_rules_to'],$GLOBALS['sysutil_rewrite_rules_from'], @$_SERVER['REQUEST_URI']);
>     	$_SERVER['REQUEST_URI'] = preg_replace('/^\/('.str_replace(',','|',CUBE_UTILS_ML_LANGS).')/','',$_SERVER['REQUEST_URI']);

>         $_SERVER['HTTP_REFERER_ORIG'] =  @$_SERVER['HTTP_REFERER'] ;
>         $_SERVER['HTTP_REFERER'] = str_replace($GLOBALS['sysutil_rewrite_rules_to'], $GLOBALS['sysutil_rewrite_rules_from'], @$_SERVER['HTTP_REFERER']);
>     	$_SERVER['HTTP_REFERER'] = preg_replace('/^\/('.str_replace(',','|',CUBE_UTILS_ML_LANGS).')/','',$_SERVER['HTTP_REFERER']);
>         $_SERVER['QUERY_STRING'] = preg_replace('/&$/', '', $_SERVER['QUERY_STRING']);
>         $_SERVER['REQUEST_URI'] = preg_replace('/[#&\?]$/', '', $_SERVER['REQUEST_URI']);
>         ob_start('sysutil_url_rewrite');
> //      $this->mController->mRoot->mDelegateManager->add("Legacy_ThemeRenderTarget.ContentFilter", 'sysutil_url_rewrite_ref');
>     }
> }
> function sysutil_url_rewrite_ref( &$s )
> {
>     $s = sysutil_url_rewrite( $s );
> }

> function sysutil_url_rewrite( $s ) {
>     $sysutil_rewrite_rules_from1 = preg_replace('/^(.*)$/e','"/(".preg_quote(XOOPS_URL,"/")."|\"".$GLOBALS["sysutil_rewrite_abs_offset"]."|\'".$GLOBALS["sysutil_rewrite_abs_offset"].")".preg_quote("\\1","/")."/"',$GLOBALS['sysutil_rewrite_rules_from']);
>     $sysutil_rewrite_rules_to1 = preg_replace('/^(.*)$/','\\\1\1',$GLOBALS['sysutil_rewrite_rules_to']);
>     
>     $sysutil_rewrite_rules_from2 = array_merge($GLOBALS['sysutil_rewrite_special_from'],$sysutil_rewrite_rules_from1);
>     $sysutil_rewrite_rules_to2 = array_merge($GLOBALS['sysutil_rewrite_special_to'], $sysutil_rewrite_rules_to1);
> if(0) {
>     if (strpos($_SERVER['REQUEST_URI'],'/admin/')===false && strpos($_SERVER['REQUEST_URI'],'/admin.php')===false) {
>         if (!empty($_GET[CUBE_UTILS_ML_PARAM_NAME])) {
>           $ml = $_GET[CUBE_UTILS_ML_PARAM_NAME];
>         } else if (!empty($_COOKIE[CUBE_UTILS_ML_PARAM_NAME])) {
>           $ml = $_COOKIE[CUBE_UTILS_ML_PARAM_NAME];
>         }
>         if (!empty($ml)) {
>             $sysutil_rewrite_prefix = '('.preg_quote(XOOPS_URL,'/').'|"'.$GLOBALS['sysutil_rewrite_abs_offset'].'|\''.$GLOBALS['sysutil_rewrite_abs_offset'].')';
>             $sysutil_rewrite_rules_from2[] = '/'.$sysutil_rewrite_prefix.'\/(?!'.$ml.')/';
>             $sysutil_rewrite_rules_to2[] = '\1/'.$ml.'/\2';
>             $sysutil_rewrite_rules_from2[] = '/'.$sysutil_rewrite_prefix.'\/('.str_replace(',','|',CUBE_UTILS_ML_LANGS).')\/([^\'"]*?)ml_lang=([a-z][a-z])/';
>             $sysutil_rewrite_rules_to2[] = '\1/\4/\3';

>             $sysutil_rewrite_rules_from2[] = '/'.$sysutil_rewrite_prefix.'\/('.str_replace(',','|',CUBE_UTILS_ML_LANGS).')\/(([^\'"]*?\/)?admin)/';
>             $sysutil_rewrite_rules_to2[] = '\1/\3';

>             $sysutil_rewrite_rules_from2[] = '/'.$sysutil_rewrite_prefix.'\/('.str_replace(',','|',CUBE_UTILS_ML_LANGS).')\/(modules\/user\/)/';
>             $sysutil_rewrite_rules_to2[] = '\1/\3';

>             $sysutil_rewrite_rules_from2[] = '/'.$sysutil_rewrite_prefix.'\/([^\'\"]*?)[\?\&]([\'\"])/';
>             $sysutil_rewrite_rules_to2[] = '\1/\2\3';
>         }
>     }
> }
> //    var_dump($sysutil_rewrite_rules_from2);var_dump($sysutil_rewrite_rules_to2);
>     $s = preg_replace($sysutil_rewrite_rules_from2, $sysutil_rewrite_rules_to2, $s) ;
>     return $s;
> }