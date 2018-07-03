### base
- {GET} `/` : open intro (web)

### apps
- {GET} `/apps` : get apps
- {GET} `/apps/:srl` : get app
- {POST} `/apps` : add app
- {PATCH} `/apps/:srl` : edit app
- {DELETE} `/apps/:srl` : delete app

### articles
- {GET} `/articles` : get articles
- {GET} `/articles/:srl` get article
- {POST} `/articles` : add article
- {PATCH} `/articles/:srl` : edit article
- {DELETE} `/articles/:srl` : delete article

### categories
- {GET} `/categories` : get categories
- {GET} `/categories/:srl` : get category
- {POST} `/categories` : add category
- {PATCH} `/categories/:srl` : edit category
- {DELETE} `/categories/:srl` : delete category

### files
- {GET} `/files` : get files
- {GET} `/files/:srl` : get file
- {POST} `/files` : add file
- {PATCH} `/files/:srl` : edit file
- {DELETE} `/files/:srl` : delete file

### json
- {GET} `/json` : get json list
- {GET} `/json/:srl` : get json
- {POST} `/json` : add json
- {PATCH} `/json/:srl` : edit json
- {DELETE} `/json/:srl` : delete json

### nests
- {GET} `/nests` : get nests
- {GET} `/nests/:srl` : get nest
- {POST} `/nests` : add nest
- {PATCH} `/nests/:srl` : edit nest
- {DELETE} `/nests/:srl` : delete nest

### users
- {GET} `/users` : get users
- {GET} `/users/:srl` : get user
- {POST} `/users` : add user
- {PATCH} `/users/:srl` : edit user
- {DELETE} `/users/:srl` : delete user

### auth
- {POST} `/auth/login` : post login
- {POST} `/auth/logout` : post logout
- {POST} `/token/token-make` : make token (사용할지 고민중..)
- {POST} `/token/token-decode` : decode token (사용할지 고민중..)
- {POST} `/token/token-revoke` : revoke token
