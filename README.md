// What are some differences between interfaces and types in TypeScript? 

দুটোই টাইপ ডিফাইন করতে ব্যবহার হয়, 
interface একই নামে একাধিকবার লিখলে merge হয়, error দেয় না
type একই নামে দুইবার লিখলে error দেয় ।



//Explain the difference between any, unknown, and never types in TypeScript.
any তে typescript কোনো টাইপ চেক করে না , unknown এ typescript ব্যবহার করার আগে টাইপ চেক করতে হয়, never হলো এমন টাইপ যা funtion function কখনো কিছু return করে না ।
