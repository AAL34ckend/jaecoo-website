# Sistem Dealer Jaecoo

Stack: HTML/CSS/JS + Flask (Python) + PostgreSQL. Desain mengikuti template Anda, semua isi dinamis dari database.

## Menjalankan
```bash
createdb jaecoo
psql -d jaecoo -f schema.sql
pip install -r requirements.txt
export DATABASE_URL="dbname=jaecoo user=postgres password=PASSWORD host=localhost"
export ADMIN_USER=admin ADMIN_PASS=passwordkuat SECRET_KEY=acak-panjang
python app.py
```
- Landing page: http://localhost:5000
- Admin: http://localhost:5000/admin

Data di schema.sql hanyalah contoh. Ganti nomor WhatsApp, model, spesifikasi, dan harga lewat Admin.
# jaecoo-website
