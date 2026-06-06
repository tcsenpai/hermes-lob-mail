# HTML Letter Templates for Lob

All templates use inline CSS (Lob requirement). Page size: US Letter (8.5x11").

**IMPORTANT:** Add `margin-top: 220px` on the content wrapper when using `address_placement: top_first_page` to avoid overlap with the address block.

## Formal Letter

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    @page { size: letter; margin: 0; }
    body {
      font-family: Georgia, 'Times New Roman', serif;
      font-size: 12pt;
      line-height: 1.6;
      color: #1a1a1a;
      margin: 0;
      padding: 0;
    }
    .content {
      margin-top: 220px;
      padding: 0 72px;
    }
    .sender { text-align: right; margin-bottom: 40px; font-size: 10pt; color: #555; }
    .date { text-align: right; margin-bottom: 30px; }
    .recipient { margin-bottom: 30px; }
    .subject { font-weight: bold; margin-bottom: 20px; text-decoration: underline; }
    .body { text-align: justify; }
    .closing { margin-top: 40px; }
    .signature { margin-top: 60px; }
  </style>
</head>
<body>
  <div class="content">
    <div class="sender">
      {{sender_name}}<br>
      {{sender_address}}<br>
      {{sender_city}}, {{sender_state}} {{sender_zip}}
    </div>
    <div class="date">{{letter_date}}</div>
    <div class="recipient">
      {{recipient_name}}<br>
      {{recipient_address}}<br>
      {{recipient_city}}, {{recipient_state}} {{recipient_zip}}
    </div>
    <div class="subject">Re: {{subject}}</div>
    <div class="body">
      <p>Dear {{recipient_name}},</p>
      <p>{{body_paragraph_1}}</p>
      <p>{{body_paragraph_2}}</p>
      <p>{{body_paragraph_3}}</p>
    </div>
    <div class="closing"><p>Sincerely,</p></div>
    <div class="signature">{{sender_name}}</div>
  </div>
</body>
</html>
```

## Casual Letter

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    @page { size: letter; margin: 0; }
    body {
      font-family: 'Segoe UI', Helvetica, Arial, sans-serif;
      font-size: 11pt;
      line-height: 1.7;
      color: #2d2d2d;
      margin: 0;
      padding: 0;
    }
    .content {
      margin-top: 220px;
      padding: 0 72px;
    }
    .date { text-align: right; margin-bottom: 20px; color: #888; }
    .greeting { font-size: 14pt; margin-bottom: 20px; }
    .body p { margin-bottom: 16px; }
    .closing { margin-top: 40px; font-style: italic; }
    .signature { margin-top: 50px; font-weight: bold; font-size: 13pt; }
  </style>
</head>
<body>
  <div class="content">
    <div class="date">{{letter_date}}</div>
    <p class="greeting">Hey {{recipient_name}},</p>
    <div class="body">
      <p>{{body_paragraph_1}}</p>
      <p>{{body_paragraph_2}}</p>
    </div>
    <div class="closing"><p>Cheers,</p></div>
    <div class="signature">{{sender_name}}</div>
  </div>
</body>
</html>
```

## Postcard

Front: image/title. Back: message + address block.

```html
<!-- BACK SIDE -->
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8">
<style>
  @page { size: 4in 6in; margin: 0; }
  body { font-family: Helvetica, Arial, sans-serif; margin: 0; padding: 20px; width: 3.6in; height: 5.6in; font-size: 10pt; }
  .message { width: 50%; float: left; border-right: 1px solid #ccc; padding-right: 15px; }
  .address { width: 45%; float: right; padding-left: 15px; }
</style>
</head>
<body>
  <div class="message">
    <p>{{back_message}}</p>
    <p style="margin-top:30px;font-style:italic;">— {{sender_name}}</p>
  </div>
  <div class="address">
    <p><strong>{{recipient_name}}</strong><br>{{recipient_address}}<br>{{recipient_city}}, {{recipient_state}} {{recipient_zip}}</p>
  </div>
</body>
</html>
```
