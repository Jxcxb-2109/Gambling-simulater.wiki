
@echo off
title Casino Game
color 0a

set money=100

:menu
cls
echo ===============================
echo      🎰 CASINO GAME 🎰
echo ===============================
echo Dein Geld: %money% Euro
echo.
echo Wähle ein Spiel:
echo [1] Zahlen-Roulette (1-6)
echo [2] 50/50 Gamble
echo [3] Beenden
echo.
set /p choice=Deine Auswahl: 

if "%choice%"=="1" goto roulette
if "%choice%"=="2" goto gamble
if "%choice%"=="3" exit

goto menu

:roulette
cls
echo ======== ROULETTE =========
echo Dein Geld: %money% Euro
set /p bet=Setze deinen Einsatz: 

if %bet% GTR %money% (
    echo Du hast nicht genug Geld!
    pause
    goto menu
)

set /p guess=Zahl wählen (1-6): 
echo Drehe...
timeout /t 1 >nul

set /a roll=%random% %% 6 + 1

echo Die Kugel landet auf: %roll%

if "%guess%"=="%roll%" (
    set /a gain=%bet%*5
    set /a money=%money%+%gain%
    echo GEWONNEN! Du bekommst %gain% Euro!
) else (
    set /a money=%money%-%bet%
    echo VERLOREN! %bet% Euro weg.
)
pause
goto menu

:gamble
cls
echo ======== 50/50 GAMBLE ========
echo Dein Geld: %money% Euro
set /p bet=Setze deinen Einsatz: 

if %bet% GTR %money% (
    echo Du hast nicht genug Geld!
    pause
    goto menu
)

echo Entscheide: Kopf oder Zahl?
echo [1] Kopf
echo [2] Zahl
set /p pick=Deine Wahl: 

set /a coin=%random% %% 2 + 1

if "%pick%"=="%coin%" (
    set /a money=%money%+%bet%
    echo GEWONNEN! Du verdienst %bet% Euro!
) else (
    set /a money=%money%-%bet%
    echo VERLOREN! %bet% Euro weg.
)

pause
goto menu
