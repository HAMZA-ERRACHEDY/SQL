SELECT * FROM layoffs ;
SELECT * FROM layoffs_copy ;


**Copy Data from a table to a new table**
```sql
CREATE TABLE layoffs_copy 
LIKE layoffs ;
INSERT layoffs_copy
SELECT * FROM layoffs ;
```
**Standardization Data**
```sql
SELECT company, TRIM(company)
FROM layoffs_copy ;

UPDATE layoffs_copy
SET company = TRIM(company) ;
```
-- _____________________________________________________
```sql
SELECT DISTINCT industry
FROM layoffs_copy ;

SELECT * FROM layoffs_copy 
WHERE industry LIKE 'Crypto%' ; -- To find any industry start with Crypto 

UPDATE layoffs_copy
SET industry = 'Crypto'
WHERE industry LIKE 'Crypto%' ;
```
-- _____________________________________________________
```sql
SELECT *
FROM layoffs_copy ;

SELECT country, TRIM(TRAILING '.' FROM country)
FROM layoffs_copy ;

UPDATE layoffs_copy
SET country = TRIM(TRAILING '.' FROM country) -- The New wanted value  
WHERE country LIKE 'United States%' ;
```
-- _____________________________________________________
```sql
SELECT `date`, 
STR_TO_DATE(`date`, '%m/%d/%Y') -- change string to date 
FROM layoffs_copy ;

UPDATE layoffs_copy
SET `date` = STR_TO_DATE(`date`, '%m/%d/%Y') ;

ALTER TABLE layoffs_copy
MODIFY COLUMN `date` DATE ; -- Change data type

SELECT * FROM layoffs_copy ;
```

-- Deal with NULLS and BLANKS 
-- Popularizing Data : Airbnb for example , look for what type of industry is it and Popularize it on all the other NULL or BLANK Cells 
```sql
SELECT *
FROM layoffs_copy 
WHERE industry IS NULL
OR industry = '' ;
```
**make a self join to see the 2 industry column side by side**
```sql
SELECT t1.industry, t2.industry 
FROM layoffs_copy t1 
JOIN layoffs_copy t2 
ON t1.company = t2.company
WHERE ( t1.industry IS NULL OR t1.industry = '' )
AND t2.industry IS NOT NULL ;
```

**did an update to fill the blank one but it didint work**
```sql
UPDATE layoffs_copy t1 
JOIN layoffs_copy t2 
	ON t1.company = t2.company
SET t1.industry = t2.industry
WHERE ( t1.industry IS NULL OR t1.industry = '' )
AND t2.industry IS NOT NULL ; 
```
-- here i ill try to change the blank cells to NULL 

UPDATE layoffs_copy
SET industry = NULL 
WHERE industry ='' ;

-- ill try the update again after changing the blank with null 

UPDATE layoffs_copy t1 
JOIN layoffs_copy t2 
	ON t1.company = t2.company
SET t1.industry = t2.industry
WHERE t1.industry IS NULL 
AND t2.industry IS NOT NULL ; 

-- and here we goooo it worked perfectly 

SELECT * FROM layoffs_copy
WHERE company = 'airbnb';

-- Except Ballys Interactive still appear as null cus it has no reference 

SELECT *
FROM layoffs_copy 
WHERE industry IS NULL ;

-- as last cleaning step i noticed that this two column has lots of null which will certenly impact my results therfore ill deletet to get more accurate data 

SELECT * FROM layoffs_copy
WHERE total_laid_off IS NULL 
AND percentage_laid_off IS NULL ;

DELETE 
FROM layoffs_copy
WHERE total_laid_off IS NULL 
AND percentage_laid_off IS NULL ;


