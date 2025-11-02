<template>
  <div class="page-wrapper">
    <div class="tao-ma-container">
      <h2 class="page-title animate-gradient">🧩 TRÌNH TẠO & TRUY XUẤT MÃ HÀNG</h2>

      <!-- FORM -->
      <div class="card glass-card animate-up">
        <h5 class="fw-bold mb-3">📦 Nhập thông tin hàng hóa</h5>
        <div class="grid">
          <div class="form-group"><label>Tên NCC</label><input v-model="form.tenNCC" placeholder="VD: Phước An" /></div>
          <div class="form-group"><label>Tên hàng</label><input v-model="form.tenHang" placeholder="VD: Áo thun cotton" /></div>
          <div class="form-group small"><label>Size</label><input v-model="form.size" placeholder="VD: M, L, XL" /></div>
          <div class="form-group small"><label>ĐVT</label><input v-model="form.dvt" placeholder="VD: cái, ri..." /></div>

          <div class="form-group check"><label><input type="checkbox" v-model="form.nhapTheoLo" /> Nhập theo lô</label></div>

          <template v-if="form.nhapTheoLo">
            <div class="form-group small"><label>Số lượng lô</label><input v-model.number="form.soLo" type="number" /></div>
            <div class="form-group small"><label>Số cái / lô</label><input v-model.number="form.soCaiMotLo" type="number" /></div>
            <div class="form-group small"><label>Giá 1 lô</label><input :value="formatView(form.giaLo)" @input="formatLive($event, 'giaLo')" /></div>
          </template>
          <div class="form-group small">
  <label>Tổng số lượng</label>
  <input v-model.number="form.tongSoLuong" type="number" placeholder="VD: 120" />
</div>

          <div class="form-group small"><label>Lợi nhuận (%)</label><input v-model.number="form.loiNhuan" type="number" /></div>
          <div class="form-group small"><label>Giá nhập (1 cái)</label><input :value="formatView(form.giaNhap)" readonly class="readonly" /></div>
          <div class="form-group small"><label>Giá bán (1 cái)</label><input :value="giaBanView" readonly class="readonly" /></div>
          <div class="form-group small">
  <label>Thành tiền</label>
  <input :value="formatView(thanhTien)" readonly class="readonly" />
</div>

        </div>
        <button class="btn-main" @click="taoMaHang">🚀 TẠO MÃ & LƯU</button>
      </div>

      <!-- KẾT QUẢ -->
      <transition name="fade">
        <div v-if="maHang" class="card result-card animate-up">
          <h5 class="fw-bold mb-3">🔍 Kết quả mã hàng</h5>
          <div class="ma-hang-box">
            <span>{{ maHang }}</span>
            <button class="copy-btn" @click="copyMa">📋 Copy</button>
          </div>
          <div v-if="dienGiai" class="dien-giai">
            <p v-for="(val, key) in dienGiai" :key="key"><b>{{ key }}:</b> {{ val }}</p>
          </div>
         <div v-if="qrDataUrl" class="qr-box-row">
  <div class="qr-col">
    <img :src="qrDataUrl" alt="QR Code" />
    <button class="btn-outline" @click="downloadQR">📥 Tải QR</button>
  </div>

  <div class="info-col">
    <h6 class="fw-bold mb-2">📘 Giải thích mã hàng</h6>
    <ul class="explain-list">
      <li><b>🧾 Mã hàng:</b> {{ maHang }}</li>
      <li><b>🏭 NCC:</b> {{ form.tenNCC }}</li>
      <li><b>📦 Tên hàng:</b> {{ form.tenHang }}</li>
      <li><b>📏 Size:</b> {{ form.size || "-" }}</li>
      <li><b>📚 ĐVT:</b> {{ form.dvt || "-" }}</li>
      <li v-if="form.nhapTheoLo"><b>📦 Số lô:</b> {{ form.soLo }} | <b>Số cái/lô:</b> {{ form.soCaiMotLo }}</li>
      <li><b>💰 Giá nhập/lô:</b> {{ formatView(form.giaLo) }} ₫</li>
      <li><b>💸 Giá nhập/1 cái:</b> {{ formatView(form.giaNhap) }} ₫</li>
      <li><b>🏷 Giá bán/1 cái:</b> {{ giaBanView }}</li>
      <li><b>📦 Tổng SL:</b> {{ form.tongSoLuong }}</li>
      <li><b>📊 Lợi nhuận:</b> {{ form.loiNhuan }}%</li>
      <li><b>💵 Thành tiền:</b> {{ formatView(thanhTien) }} ₫</li>
    </ul>
  </div>
</div>

        </div>
      </transition>

      <!-- TRA CỨU -->
      <div class="card glass-card animate-up">
        <h5 class="fw-bold mb-3">🧠 Tra cứu thông tin từ CSDL</h5>
        <div class="grid-2 mb-3">
          <input v-model="truyMa" placeholder="Nhập mã hàng..." />
          <button class="btn-outline" @click="truyXuatMa">🔎 Tra cứu</button>
        </div>
        <div class="grid-2">
          <input v-model="qrLink" placeholder="Dán URL ảnh QR hoặc text QR..." />
          <button class="btn-outline" @click="truyXuatQR">🧩 Tra bằng QR</button>
        </div>

        <transition name="fade">
          <div v-if="ketQuaGiaiMa" class="alert-box">
            <pre>{{ ketQuaGiaiMa }}</pre>
            <div v-if="qrAnh" class="text-center mt-2">
              <img :src="qrAnh" class="qr-preview" />
            </div>
          </div>
        </transition>
      </div>

      <transition name="fade"><div v-if="toast" class="toast">{{ toast }}</div></transition>
      <!-- DANH SÁCH MÃ TRONG SHEET -->
<div class="card glass-card animate-up">
  <h5 class="fw-bold mb-3">🧾 Danh sách mã hàng trong Sheet</h5>
  <button class="btn-outline mb-3" @click="taiDanhSach">🔄 Tải danh sách</button>
  
  <table class="data-table">
    <thead>
      <tr>
        <th>✔</th>
        <th>Mã hàng</th>
        <th>Tên hàng</th>
        <th>Thời gian tạo</th>
        <th>QR</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(r, i) in danhSach" :key="i">
        <td><input type="checkbox" v-model="chonList" :value="r" /></td>
        <td>{{ r.ma_hang }}</td>
        <td>{{ r.ten_hang }}</td>
        <td>{{ r.thoi_gian_tao_ma }}</td>
        <td><img :src="r.qr" class="qr-mini" /></td>
      </tr>
    </tbody>
  </table>

  <button class="btn-main mt-3" @click="inTem">🖨 In tem dán</button>
</div>

<!-- POPUP IN TEM -->
<div v-if="hienIn" class="print-overlay">
  <div class="print-area">
    <div v-for="(r, i) in chonList" :key="i" class="tem">
      <div class="ma">{{ r.ma_hang }}</div>
      <img :src="r.qr" />
    </div>
  </div>
  <button class="btn-outline mt-3" @click="thucIn">📠 In ngay</button>
  <button class="btn-outline mt-3" @click="hienIn=false">❌ Đóng</button>
</div>

    </div>
  </div>
  
</template>

<script>
import QRCode from "qrcode";
const API_URL =
  "https://script.google.com/macros/s/AKfycbzB6iboFtkrlPg9i17Z2mo4GoUE6GXyMxlKBsnWBZDZ-2FU9NH9gcqEGLOsDCllSnt1/exec";

export default {
  data() {
    return {
      form: {
        tenNCC: "",
        tenHang: "",
        size: "",
        dvt: "",
        nhapTheoLo: false,
        soLo: 0,
        soCaiMotLo: 0,
        giaLo: 0,
        giaNhap: 0,
        loiNhuan: 0,
        tongSoLuong: 0, // ✅ thêm dòng này
      },
      maHang: "",
      qrDataUrl: "",
      dienGiai: null,
      truyMa: "",
      qrLink: "",
      ketQuaGiaiMa: null,
      qrAnh: "",
      toast: "",
       danhSach: [],   // dữ liệu lấy từ sheet
      chonList: [],   // danh sách các hàng được tick chọn
      hienIn: false,  // trạng thái hiển thị popup in
    };
  },
  computed: {
    giaBanView() {
      const f = this.form;
      if (!f.giaNhap) return "";
      const giaBan = this.lamTronLenNghin(f.giaNhap * (1 + f.loiNhuan / 100));
      return giaBan ? giaBan.toLocaleString("vi-VN") + " ₫" : "";
    },
    thanhTien() {
    return this.form.giaNhap * this.form.tongSoLuong || 0;
  }
  },
watch: {
  "form.giaLo"() {
    this.tinhGiaNhap();
    this.tinhTongSoLuong();
  },
  "form.soCaiMotLo"() {
    this.tinhGiaNhap();
    this.tinhTongSoLuong();
  },
  "form.soLo"() {
    this.tinhTongSoLuong();
  }
},

  methods: {
    async taiDanhSach() {
    try {
      const res = await fetch(`${API_URL}?action=getAll`);
      const json = await res.json();
      if (json.success) {
        this.danhSach = json.items;
        this.toast = `✅ Đã tải ${json.items.length} dòng`;
        setTimeout(() => (this.toast = ""), 2000);
      } else {
        alert("⚠️ Không lấy được dữ liệu!");
      }
    } catch (e) {
      alert("❌ Lỗi khi tải danh sách! Kiểm tra GAS.");
    }
  },

  inTem() {
    if (this.chonList.length === 0) return alert("⚠️ Chọn ít nhất 1 hàng để in!");
    this.hienIn = true;
  },

  thucIn() {
    window.print();
  },

      tinhTongSoLuong() {
    this.form.tongSoLuong = this.form.soLo * this.form.soCaiMotLo;
  },
    tinhGiaNhap() {
      if (this.form.nhapTheoLo && this.form.giaLo && this.form.soCaiMotLo)
        this.form.giaNhap = Math.floor(this.form.giaLo / this.form.soCaiMotLo);
    },
    lamTronLenNghin(so) {
      return Math.ceil(so / 1000) * 1000;
    },
    formatLive(e, f) {
      const v = e.target.value.replace(/[^\d]/g, "");
      this.form[f] = +v;
      e.target.value = v ? (+v).toLocaleString("vi-VN") : "";
    },
    formatView(n) {
      return n ? n.toLocaleString("vi-VN") : "";
    },
    removeAccents(str) {
      return str.normalize("NFD").replace(/[\u0300-\u036f]/g, "").replace(/đ/g, "d").replace(/Đ/g, "D");
    },

    async taoMaHang() {
      const f = this.form;
      if (!f.tenNCC || !f.tenHang) return alert("⚠️ Nhập đủ thông tin!");

      const phan1 = this.removeAccents(f.tenNCC).split(" ").map(w => w[0].toUpperCase()).join("");
      const phan2 = new Date().getFullYear().toString().slice(-2);
      const bo000 = Math.floor((f.nhapTheoLo ? f.giaLo : f.giaNhap) / 1000);
      const phan3 = bo000 * 2;
      const phan4 = f.nhapTheoLo ? String(f.soCaiMotLo) : "";
      const giaNhap1Cai = f.nhapTheoLo ? f.giaLo / (f.soCaiMotLo || 1) : f.giaNhap;
      const giaBan = this.lamTronLenNghin(giaNhap1Cai * (1 + f.loiNhuan / 100));
      const base = Math.floor(giaBan / 1000);
      const len = base.toString().length;
      const cong = len === 1 ? 1 : len === 2 ? 10 : len === 3 ? 100 : 1000;
      const giaMa = base + cong;
      let soGia = giaMa < 100 ? Math.floor(giaMa / 10) + 1 : Math.floor(giaMa / 100) + 1;
      soGia %= 10;
      const phan5 = `${soGia}${giaMa}`;
      this.maHang = `${phan1}${phan2}${phan3}${phan4}${phan5}`;

const qrText = `
${this.maHang} |${f.tenHang}|Nhập/lô: ${this.formatView(f.giaLo)}₫ |Nhập/cái: ${this.formatView(giaNhap1Cai)}₫|Bán/1c: ${this.formatView(giaBan)}₫ | `;



      this.qrDataUrl = await QRCode.toDataURL(qrText, { width: 200, margin: 2 });

   const payload = {
  ma_hang: this.maHang,
  ten_hang: f.tenHang,
  nha_cung_cap: f.tenNCC,
  size: f.size,
  dvt: f.dvt,
  gia_nhap_1_cai: giaNhap1Cai,
  gia_ban_1_cai: giaBan,
  thanh_tien: this.thanhTien,
  loi_nhuan: f.loiNhuan,
  so_lo: f.soLo,
  so_cai_mot_lo: f.soCaiMotLo,
  gia_nhap_1_lo: f.giaLo,
  tong_so_luong: f.tongSoLuong,
  qr: this.qrDataUrl,
};

const now = new Date();
payload.thoi_gian_tao_ma = now.toLocaleString("vi-VN"); // ✅ lưu thời gian tạo mã


      await fetch(API_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload),
        mode: "no-cors",
      });

      this.toast = "✅ Đã tạo mã & lưu vào Sheet!";
      setTimeout(() => (this.toast = ""), 2000);
    },

   async truyXuatMa() {
  const res = await fetch(`${API_URL}?action=getItem&ma_hang=${this.truyMa}`);
  const json = await res.json();
  if (json.success) {
    const i = json.item;
    this.ketQuaGiaiMa = `
🟢 ${i.ma_hang}
📦 ${i.ten_hang}
🏭 NCC: ${i.nha_cung_cap}
📏 Size: ${i.size}
📚 ĐVT: ${i.dvt}
📦 Giá nhập (1 lô): ${i.gia_nhap_1_lo || "-"}
💸 Giá nhập (1 cái): ${i.gia_nhap_1_cai}
💰 Giá bán (1 cái): ${i.gia_ban_1_cai}
📦 Số lô: ${i.so_lo}
📦 Số cái/lô: ${i.so_cai_mot_lo}`;
    this.qrAnh = i.qr || "";
  } else {
    this.ketQuaGiaiMa = "❌ Không tìm thấy mã hàng!";
    this.qrAnh = "";
  }
},

async truyXuatQR() {
  if (!this.qrLink.trim()) return alert("⚠️ Dán nội dung QR hoặc text QR!");
  
  // Giải mã nội dung QR để lấy mã hàng
  const match = this.qrLink.match(/MÃ HÀNG:\s*([A-Za-z0-9]+)/);
  if (!match) return alert("❌ Không nhận diện được mã hàng trong QR!");
  
  this.truyMa = match[1];
  await this.truyXuatMa();
}
,

   async truyXuatQR() {
  if (!this.qrLink.trim()) return alert("⚠️ Dán nội dung QR hoặc text QR!");
  
  // Giải mã nội dung QR để lấy mã hàng
  const match = this.qrLink.match(/MÃ HÀNG:\s*([A-Za-z0-9]+)/);
  if (!match) return alert("❌ Không nhận diện được mã hàng trong QR!");
  
  this.truyMa = match[1];
  await this.truyXuatMa();
}
,

    copyMa() {
      navigator.clipboard.writeText(this.maHang);
      this.toast = "📋 Đã copy!";
      setTimeout(() => (this.toast = ""), 2000);
    },
    downloadQR() {
      const a = document.createElement("a");
      a.href = this.qrDataUrl;
      a.download = `${this.maHang}.png`;
      a.click();
    },
  },
};
</script>

<style scoped>
.page-wrapper { background:#111; min-height:100vh; padding:40px 0; color:#f1f1f1; display:flex; justify-content:center; }
.page-title { text-align:center; font-size:1.8rem; font-weight:700; background:linear-gradient(90deg,#00bcd4,#1e90ff,#00bcd4);
  -webkit-background-clip:text; -webkit-text-fill-color:transparent; animation:gradient-move 3s infinite linear; }
@keyframes gradient-move {0%{background-position:0%}100%{background-position:200%}}
.tao-ma-container{width:900px}
.card{border-radius:16px;background:rgba(255,255,255,0.05);padding:20px 28px;margin-bottom:24px;backdrop-filter:blur(10px);box-shadow:0 0 25px rgba(0,0,0,.3)}
.grid{display:flex;flex-wrap:wrap;gap:16px}
.form-group{flex:1;min-width:200px;display:flex;flex-direction:column}
.form-group.small{flex-basis:150px}
.form-group label{font-weight:600;font-size:.9rem;margin-bottom:4px;color:#9ad0ff}
.form-group input{border:none;border-radius:8px;padding:8px 12px;background:rgba(255,255,255,0.1);color:#fff;transition:.2s;}
.form-group input:focus{background:rgba(255,255,255,0.15);outline:2px solid #00bcd4}
.readonly{background:rgba(255,255,255,0.15);text-align:center;font-weight:600;color:#f0f8ff}
.btn-main{width:100%;margin-top:20px;padding:10px;font-weight:700;color:#fff;background:linear-gradient(90deg,#00bcd4,#1e90ff);border:none;border-radius:8px;cursor:pointer;transition:.2s}
.btn-main:hover{transform:scale(1.05)}
.result-card .ma-hang-box{display:flex;justify-content:space-between;align-items:center;font-size:1.3rem;background:#0b2239;padding:10px 14px;border-radius:10px;}
.copy-btn{background:#00bcd4;color:#fff;border:none;padding:4px 10px;border-radius:8px;cursor:pointer}
.copy-btn:hover{background:#1e90ff}
.qr-box{text-align:center;margin-top:16px}
.qr-box img{width:160px;height:160px;background:#fff;padding:6px;border-radius:12px;box-shadow:0 0 8px rgba(0,188,212,0.4)}
.qr-preview {
  width: 160px;
  height: 160px;
  background: #fff;
  padding: 6px;
  border-radius: 12px;
  box-shadow: 0 0 8px rgba(0,188,212,0.4);
}

.btn-outline{margin-top:6px;border:1px solid #00bcd4;background:transparent;color:#00bcd4;padding:5px 12px;border-radius:6px;cursor:pointer;transition:.2s}
.btn-outline:hover{background:#00bcd4;color:#fff}
.toast{position:fixed;bottom:20px;right:20px;background:#00bcd4;color:#fff;padding:12px 18px;border-radius:8px;}
.data-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}
.data-table th, .data-table td {
  border-bottom: 1px solid rgba(255,255,255,0.2);
  padding: 6px 8px;
  text-align: center;
}
.data-table th {
  background: rgba(0,188,212,0.15);
  color: #00bcd4;
}
.qr-mini {
  width: 60px;
  height: 60px;
  background: #fff;
  border-radius: 8px;
  padding: 3px;
}

/* popup in */
.print-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.8);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  color: #fff;
}
.print-area {
  background: #fff;
  padding: 20px;
  border-radius: 12px;
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
}
.tem {
  width: 200px;
  text-align: center;
  border: 1px solid #000;
  padding: 10px;
  border-radius: 10px;
}
.tem img {
  width: 160px;
  height: 160px;
  margin-top: 8px;
}
.tem .ma {
  font-weight: bold;
  font-size: 1.1rem;
  color: #000;
}
@media print {
  body * { visibility: hidden; }
  .print-area, .print-area * { visibility: visible; }
  .print-area {
    position: absolute;
    left: 0;
    top: 0;
  }
}
.qr-box-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 20px;
  margin-top: 20px;
}
.qr-col {
  text-align: center;
}
.qr-col img {
  width: 160px;
  height: 160px;
  background: #fff;
  padding: 6px;
  border-radius: 12px;
  box-shadow: 0 0 8px rgba(0,188,212,0.4);
}
.info-col {
  flex: 1;
  background: rgba(255,255,255,0.05);
  padding: 14px 18px;
  border-radius: 12px;
  color: #cfeaff;
}
.info-col h6 {
  margin-bottom: 10px;
  color: #00bcd4;
}
.explain-list {
  list-style: none;
  padding: 0;
  margin: 0;
  line-height: 1.6;
}
.explain-list li {
  border-bottom: 1px solid rgba(255,255,255,0.1);
  padding: 4px 0;
}

</style>
