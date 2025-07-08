<head>
  <meta charset="UTF-8">
  <title>أدخل رقم الهاتف</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/intl-tel-input/17.0.8/css/intlTelInput.min.css">
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #25d366 0%, #128c7e 100%);
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      min-height: 100vh;
      margin: 0;
      padding: 40px 20px;
    }

    .container {
      background: #ffffffdd;
      color: #075e54;
      border-radius: 15px;
      padding: 30px 40px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
      width: 320px;
      max-width: 90vw;
      text-align: center;
    }

    .whatsapp-logo {
      width: 80px;
      margin-bottom: 25px;
    }

    h1 {
      font-weight: 700;
      margin-bottom: 25px;
    }

    #phone {
      width: 100%;
      padding: 14px 18px;
      font-size: 17px;
      border: 2px solid #25d366;
      border-radius: 10px;
      outline: none;
      transition: border-color 0.3s ease;
      box-sizing: border-box;
      direction: ltr;
    }

    #phone:focus {
      border-color: #128c7e;
    }

    button {
      margin-top: 25px;
      background-color: #25d366;
      border: none;
      border-radius: 12px;
      color: white;
      font-size: 18px;
      font-weight: 600;
      padding: 14px 0;
      width: 100%;
      cursor: pointer;
      transition: background-color 0.3s ease;
      box-shadow: 0 5px 15px rgba(37, 211, 102, 0.4);
    }

    button:hover {
      background-color: #128c7e;
    }

    #error-msg {
      color: #e53935;
      margin-top: 12px;
      font-weight: 600;
      display: none;
    }
  </style>
</head>