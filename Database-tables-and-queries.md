URLs:
   { *uID -> URL text }

Tokens:
   { *tID -> Token text }

Postings:
   { *uID -> [{*tID | token_location}, ...] }

Crawling queries:
1. INSERT into `URLs` IF UNIQUE `uID`
2. INSERT into `Tokens` IF UNIQUE `tID`
3. INSERT ARRAY into `Postings` UPDATE IF EXISTS

Search queries:
1. SELECT `uID` FROM `Postings` MATCH WHERE EXISTS tid1 AND tid2 AND ... AND tidN ORDER BY total distance between all tokens
|
|
