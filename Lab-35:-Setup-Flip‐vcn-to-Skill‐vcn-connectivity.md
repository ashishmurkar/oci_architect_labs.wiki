# Purpose:
To securely enable private network communication between Flip-VCN and Skill-VCN so instances and applications can access each other’s services (app, DB, shared tools) without using the public internet, supporting controlled, scalable inter-VCN connectivity.

## attaching skill vcn to drg

<img width="1912" height="896" alt="image" src="https://github.com/user-attachments/assets/060cb44d-ad15-42ef-9e06-8e3851479830" />

<img width="1902" height="864" alt="image" src="https://github.com/user-attachments/assets/9cda0001-e876-457a-8232-08e7cffce394" />

<img width="1918" height="702" alt="image" src="https://github.com/user-attachments/assets/e95c9e1c-8d88-413b-a28f-6669b2f0b0bb" />

<img width="1402" height="632" alt="image" src="https://github.com/user-attachments/assets/37b0e405-04a9-4b0b-9c89-981d9d68838d" />

## route rules creation in skill_rt (allowing traffic from skill to hub and from hub to skill)

<img width="1907" height="861" alt="image" src="https://github.com/user-attachments/assets/2da01a4f-79a0-424b-837f-f25ba61442c9" />

<img width="1919" height="846" alt="image" src="https://github.com/user-attachments/assets/8acf56c2-e45c-4243-866f-d740a4508b1b" />

<img width="1642" height="533" alt="image" src="https://github.com/user-attachments/assets/a2925b10-3d93-44c4-ac68-863689240f07" />

**from hub to skill**

<img width="1670" height="682" alt="image" src="https://github.com/user-attachments/assets/09f8d428-369e-4671-9736-6c53fc2b864a" />

<img width="1903" height="876" alt="image" src="https://github.com/user-attachments/assets/50b2f1c1-111b-4394-8853-cc66c0be2798" />

<img width="1652" height="661" alt="image" src="https://github.com/user-attachments/assets/e66d3a4e-0233-4409-9a42-7974e7f4b8da" />

## add security rules in skill_sl and hub_sl

<img width="1910" height="643" alt="image" src="https://github.com/user-attachments/assets/746a350c-ea70-4dff-bc83-5802a267e69d" />

<img width="1918" height="702" alt="image" src="https://github.com/user-attachments/assets/060b33b2-d405-43bf-b116-564da05bfd03" />

## creation of intsnaces in flip and skill compute compartments to check the connectivity

<img width="1917" height="587" alt="image" src="https://github.com/user-attachments/assets/7afb5344-abab-41b7-874c-47039d72d0b4" />

<img width="1661" height="546" alt="image" src="https://github.com/user-attachments/assets/b0be980a-76b1-4f14-a315-84663cfa512b" />

## adding route rules and sl in flip and skill rts

<img width="1912" height="860" alt="image" src="https://github.com/user-attachments/assets/37549086-9d61-454c-9ec6-7eff34c0eb3c" />

<img width="1680" height="638" alt="image" src="https://github.com/user-attachments/assets/0cddd1e8-ffe2-40b9-a9ed-20c5f90c3b6b" />

<img width="1680" height="638" alt="image" src="https://github.com/user-attachments/assets/2634d7da-30e5-4f01-a94e-e5f4476049ba" />

<img width="1667" height="758" alt="image" src="https://github.com/user-attachments/assets/feb680fb-55d1-44a6-b94f-5945b83265e6" />

<img width="1675" height="727" alt="image" src="https://github.com/user-attachments/assets/3dc947f0-60f6-4699-ad30-5b7f3d486ee9" />

<img width="1634" height="648" alt="image" src="https://github.com/user-attachments/assets/0a214597-6222-45c6-bed1-ff644c9c3fc6" />

## validation through network path analyser

<img width="1915" height="783" alt="image" src="https://github.com/user-attachments/assets/ffda9220-7079-458f-8174-ea46d956805d" />

<img width="1725" height="841" alt="image" src="https://github.com/user-attachments/assets/ae096af1-5d89-419d-bb52-5421ae808150" />

<img width="1918" height="762" alt="image" src="https://github.com/user-attachments/assets/1cf9185b-6aef-44ab-b9f5-4da83631b65e" />

<img width="1893" height="791" alt="image" src="https://github.com/user-attachments/assets/401b631b-26f4-445c-bcaa-f3d68147fa6b" />




