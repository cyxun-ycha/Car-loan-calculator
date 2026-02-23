# Car-loan-calculator
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>二手車貸款試算</title>
    <style>
        :root { --main: #2c3e50; --gold: #f39c12; }
        body { font-family: "PingFang TC", sans-serif; background: #f0f2f5; padding: 15px; }
        .app { max-width: 450px; margin: auto; background: white; border-radius: 20px; padding: 25px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); }
        h2 { text-align: center; color: var(--main); margin-bottom: 25px; }
        
        .input-box { margin-bottom: 18px; }
        label { display: block; font-size: 0.95rem; margin-bottom: 8px; font-weight: bold; color: #34495e; }
        
        .input-wrapper { position: relative; display: flex; align-items: center; }
        /* 這裡修正重疊問題 */
        .input-wrapper .prefix { 
            position: absolute; 
            left: 15px; 
            color: #7f8c8d; 
            font-weight: bold;
            pointer-events: none; /* 防止擋住點擊 */
        }
        input { 
            width: 100%; 
            padding: 12px 15px 12px 65px; /* 左側留 65px 給 NT$ 字樣 */
            border: 2px solid #edeff2; 
            border-radius: 12px; 
            font-size: 1.2rem; 
            box-sizing: border-box;
            transition: 0.3s;
        }
        input:focus { border-color: var(--main); outline: none; background: #fff; }
        
        /* 利率與期數不需要 NT$，縮短左邊距 */
        .short-prefix input { padding-left: 45px; }

        .result-panel { 
            background: var(--main); 
            color: white; 
            border-radius: 18px; 
            padding: 25px; 
            margin-top: 30px; 
            text-align: center; 
        }
        .monthly-pay { font-size: 2.8rem; font-weight: 800; color: var(--gold); margin: 10px 0; }
        .detail-row { display: flex; justify-content: space-between; margin-top: 10px; font-size: 1rem; opacity: 0.9; }
        .footer { font-size: 0.8rem; color: #95a5a6; margin-top: 20px; text-align: center; line-height: 1.5; }
    </style>
</head>
<body>

<div class="app">
    <h2>🚗 二手車貸款計算</h2>

    <div class="input-box">
        <label>車輛總價</label>
        <div class="input-wrapper">
            <span class="prefix">NT$</span>
            <input type="number" id="carPrice" value="880000" oninput="calc()">
        </div>
    </div>

    <div class="input-box">
        <label>頭期款</label>
        <div class="input-wrapper">
            <span class="prefix">NT$</span>
            <input type="number" id="downPayment" value="180000" oninput="calc()">
        </div>
    </div>

    <div class="input-box">
        <label>貸款年利率 (%)</label>
        <div class="input-wrapper short-prefix">
            <span class="prefix">％</span>
            <input type="number" id="loanRate" value="3.99" step="0.01" oninput="calc()">
        </div>
    </div>

    <div class="input-box">
        <label>分期期數 (月)</label>
        <div class="input-wrapper short-prefix">
            <span class="prefix">📅</span>
            <input type="number" id="loanMonths" value="60" oninput="calc()">
        </div>
    </div>

    <div class="result-panel">
        <div style="font-size: 1rem;">預估每月支付</div>
        <div class="monthly-pay" id="monthlyResult">NT$ 0</div>
        <div class="detail-row" style="border-top: 1px solid rgba(255,255,255,0.1); padding-top: 10px;">
            <span>貸款總額</span>
            <span id="loanTotalText">NT$ 0</span>
        </div>
    </div>

    <div class="footer">
        試算結果僅供參考，實際金額以和潤/融資公司核貸為準。<br>
        本工具採用「本息平均攤還」計算。
    </div>
</div>

<script>
function calc() {
    const price = parseFloat(document.getElementById('carPrice').value) || 0;
    const down = parseFloat(document.getElementById('downPayment').value) || 0;
    const annualRate = (parseFloat(document.getElementById('loanRate').value) || 0) / 100;
    const months = parseInt(document.getElementById('loanMonths').value) || 0;

    const loanAmount = price - down;
    document.getElementById('loanTotalText').innerText = 'NT$ ' + loanAmount.toLocaleString();

    if (loanAmount <= 0 || months <= 0) {
        document.getElementById('monthlyResult').innerText = 'NT$ 0';
        return;
    }

    const monthlyRate = annualRate / 12;
    let monthlyPay = 0;
    
    if (monthlyRate === 0) {
        monthlyPay = loanAmount / months;
    } else {
        monthlyPay = (loanAmount * monthlyRate * Math.pow(1 + monthlyRate, months)) / (Math.pow(1 + monthlyRate, months) - 1);
    }

    document.getElementById('monthlyResult').innerText = 'NT$ ' + Math.round(monthlyPay).toLocaleString();
}
calc();
</script>

</body>
</html>

