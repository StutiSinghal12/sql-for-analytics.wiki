𝒊𝒏𝒅𝒊𝒏𝒈 "𝑻𝒐𝒑𝒑𝒆𝒓" 𝒐𝒇 𝒕𝒉𝒆 𝒄𝒍𝒂𝒔𝒔 𝒖𝒔𝒊𝒏𝒈 [#𝒔𝒒𝒍](https://www.linkedin.com/feed/hashtag/?keywords=sql&highlightedUpdateUrns=urn%3Ali%3Aactivity%3A6968788470437695488)

𝐏𝐫𝐨𝐛𝐥𝐞𝐦 𝐒𝐭𝐚𝐭𝐞𝐦𝐞𝐧𝐭: ✱We have input table student having below columns:
enroll_no,name,class,total_marks
✱ We want to find the rank of the students of each class based on the total marks scored.
✱ Highest scorer should be tagged as 'Topper'.

-- 𝘚𝘵𝘦𝘱-0: 𝘋𝘪𝘴𝘱𝘭𝘢𝘺𝘪𝘯𝘨 𝘵𝘩𝘦 𝘪𝘯𝘱𝘶𝘵 𝘥𝘢𝘵𝘢
SELECT * FROM student;

-- 𝘚𝘵𝘦𝘱-1: 𝘐𝘥𝘦𝘯𝘵𝘪𝘧𝘺𝘪𝘯𝘨 𝘵𝘩𝘦 𝘛𝘰𝘱𝘱𝘦𝘳 𝘰𝘧 𝘦𝘢𝘤𝘩 𝘤𝘭𝘢𝘴𝘴
SELECT enroll_no,name,class,total_marks,
   CASE WHEN rn=1 THEN 'Topper' ELSE CAST(rn AS varchar) END result
FROM
(
SELECT *,
  DENSE_RANK() OVER(PARTITION BY class ORDER BY total_marks DESC) rn
FROM student
) s
<img width="540" alt="Screenshot 2022-08-26 at 3 59 21 PM" src="https://user-images.githubusercontent.com/78038262/186884951-b7efce22-2684-4408-86cd-0639ac407289.png">

