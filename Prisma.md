# 本番環境へのスキーマ更新

## 本番環境の環境変数を整備

```
# .env.prodを用意
vim .env.prod

# .envrcを編集し、env.prodをロード
vim .envrc

# envを読込
direnv allow

# 本番環境のDBへデプロイ
prisma migrate deploy
```

# 