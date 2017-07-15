Ми використовуємо [forking workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#forking-workflow)

## Процес роботи з git

1. створіть fork на github
2. клонуйте репо на локальний комп'ютер

```
git clone https://github.com/<username>/toloka
cd toloka
```

3. додайте посилання на оригінальне репо, щоб могти оновлюватися

```
git remote add upstream https://github.com/hurtom/toloka
```

4. оновлення

```
git pull upstream master
```

## Створення зміни

1. створіть нову локальну гілку

```
git checkout -b some-feature
```

2. додайте зміни

3. оновіться, щоб ваші зміни були у відповідності до основного репо

4. створіть комміт

```
git commit -a -m "Add some feature"
```

5. завантажте зміни на github

```
git push origin some-feature
```

6. створіть pull request на github

7. перейдіть назад на основну гілку

```
git checkout master
```