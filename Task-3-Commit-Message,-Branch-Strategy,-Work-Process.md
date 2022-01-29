# Commit Message
> การสื่อสารกันระหว่างสมาชิกในทีม การลำดับเหตุการณ์ที่ใช้อธิบายการเปลี่ยนแปลงที่เกิดขึ้นกับ Source Code ในโปรเจคของเรา

### รูปแบบของ commit messages:
```
<type>: <description>
```

### Types of commit messages:
<table>
<tr>
<th>Types</th>
<th>Description</th>
</tr>
<tr>
<td>build</td>
<td>การเปลี่ยนแปลงที่มีผลกระทบเกี่ยวกับ build system หรือ external dependencies เช่น scopes: gulp, broccoli, npm</td>
</tr>
<tr>
<td>ci</td>
<td>การเปลี่ยนแปลงที่เกี่ยวกับ CI configuration files หรือ scripts เช่น scopes: Travis, Circle, BrowserStack, SauceLabs</td>
</tr>
<tr>
<td>docs</td>
<td>การเปลี่ยนแปลงที่เกี่ยวกับเอกสาร (documentation)</td>
</tr>
<tr>
<td>feat</td>
<td>การเพิ่มฟีเจอร์ใหม่ของซอฟต์แวร์</td>
</tr>
<tr>
<td>fix</td>
<td>การแก้ไขบัคต่าง ๆ</td>
</tr>
<tr>
<td>perf</td>
<td>การเปลี่ยนแปลงโค้ดที่เพิ่มประสิทธิภาพการทำงานของซอฟต์แวร์</td>
</tr>
<tr>
<td>refactor</td>
<td>การเปลี่ยนแปลงที่เกี่ยวกับ refactoring code</td>
</tr>
<tr>
<td>style</td>
<td>การเปลี่ยนแปลงที่ไม่เกี่ยวข้องกับการทำงานของโค้ด เช่น white-space, formatting, missing semi-colons, etc</td>
</tr>
<tr>
<td>test</td>
<td>การเพิ่ม tests หรือแก้ไข tests ที่มีอยู่</td>
</tr>
<tr>
<td>add</td>
<td>การเพิ่มในส่วนโค้ดของซอฟต์แวร์ หรือการเพิ่มข้อมูลเนื้อหาภายใน wiki</td>
</tr>
<tr>
<td>edit</td>
<td>การแก้ไขในส่วนโค้ดของซอฟต์แวร์ หรือการเพิ่มข้อมูลเนื้อหาภายใน wiki</td>
</tr>

<tr>
<td>wiki</td>
<td>การเพิ่มหรือการเปลี่ยนแปลงข้อมูลภายใน wiki เท่านั้น</td>
</tr>
</table>

### Description:
```
- คำอธิบายเกี่ยวกับการ commit นั้น ๆ ที่อ่านแล้วสามารถเข้าใจว่า commit นั้นคืออะไร เกี่ยวกับอะไร
- ใช้เป็นภาษาอังกฤษ
- ความยาวไม่เกิน 75 ตัวอักษร
```

### ตัวอย่างการใช้งาน:
```
build: change node.js version to "16.13.2 LTS"
```
```
ci: 
```
```
docs: add software specification to README.md
```
```
feat: search from familiar trips
```
```
fix: handle search error
```

```
perf: speed up sql queries
```
```
refactor: separate components
```
```
style: add hours ago for unlockerView
```
```
test: edit test suites
```
```
add: new package.json file
```
```
edit: hide settings menu from aside if user role is not admin
```
```
wiki: upload member’s profile images
```

# Branching Strategy
<div align="center"><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task3/branch_strategy.jpg' width='30%'></img></div>

### Git Branch
> คือ การทำงานบน Git ที่มีการแบ่งพื้นที่ออกเป็นกิ่งก้านสาขา เพื่อเพิ่มความสะดวกและประสิทธิภาพในการทำงาน โดยเราจะแบ่ง branch ดังนี้

`Main Branches` คือ Branch หลักที่เป็นศูนย์กลาง
* main
* develop
