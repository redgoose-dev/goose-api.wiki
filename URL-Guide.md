### base
| method | url | name |
|--------|-----|------|
| GET | `/` | open intro |
| GET | `/hello` | hello world |

### apps
| method | url | name |
|--------|-----|------|
| GET | `/apps ` | get apps |
| GET | `/apps/:srl` | get app |
| POST | `/apps` | add app |
| POST | `/apps/:srl/edit` | edit app |
| POST | `/apps/:srl/delete` | delete app |

### articles
| method | url | name |
|--------|-----|------|
| GET | `/articles ` | get articles |
| GET | `/articles/:srl` | get article |
| POST | `/articles` | add article |
| POST | `/articles/:srl/edit` | edit article |
| POST | `/articles/:srl/delete` | delete article |

### categories
| method | url | name |
|--------|-----|------|
| GET | `/categories` | get categories |
| GET | `/categories/:srl` | get category |
| POST | `/categories` | add category |
| POST | `/categories/:srl/edit` | edit category |
| POST | `/categories/:srl/delete` | delete category |

### files
| method | url | name |
|--------|-----|------|
| GET | `/files` | get files |
| GET | `/files/:srl` | get file |
| POST | `/files` | add file |
| POST | `/files/:srl/edit` | edit file |
| POST | `/files/:srl/delete` | delete file |

### json
| method | url | name |
|--------|-----|------|
| GET | `/json` | get json index |
| GET | `/json/:srl` | get json |
| POST | `/json` | add json |
| POST | `/json/:srl/edit` | edit json |
| POST | `/json/:srl/delete` | delete json |

### nests
| method | url | name |
|--------|-----|------|
| GET | `/nests` | get nests |
| GET | `/nests/:srl` | get nest |
| POST | `/nests` | add nest |
| POST | `/nests/:srl/edit` | edit nest |
| POST | `/nests/:srl/delete` | delete nest |

### users
| method | url | name |
|--------|-----|------|
| GET | `/users` | get users |
| GET | `/users/:srl` | get user |
| POST | `/users` | add user |
| POST | `/users/:srl/edit` | edit user |
| POST | `/users/:srl/delete` | delete user |
| POST | `/users/:srl/change-password` | change password |

### auth
| method | url | name |
|--------|-----|------|
| POST | `/auth/login` | login |
| POST | `/auth/logout` | logout |
| POST | `/auth/token-clear` | token cleaner |