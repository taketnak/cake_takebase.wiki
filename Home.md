<h1>cake_takebase</h1>

<h2>目的</h2>
書籍やネットなどを基とした練習用のcakePHP

<h3>運用</h3>
git-flowに基づき[master][develop][release][feature-XXX][hotfix-XXX]を採用。
XXXは個別の機能名や対応障害名などでOK

<h3>メモ</h3>
```
CREATE TABLE IF NOT EXISTS `tables` (
`id` int(11) NOT NULL,
  `name` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `value` int(11) NOT NULL,
  `flag` tinyint(1) NOT NULL,
  `created` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=MyISAM AUTO_INCREMENT=6 DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```
```
ALTER TABLE `items`
 ADD PRIMARY KEY (`id`);
```
