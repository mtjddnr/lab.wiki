https://code.google.com/p/google-authenticator/

소스 빌드 작업이 필요하기 때문에 xcode나 command line tool이 설치되어 있어야 합니다.

## 1. 사이트에서 소스를 다운 받고 압축을 풉니다.
https://code.google.com/p/google-authenticator/downloads/list

## 2. 설치
압축 푼 디렉토리로 가서 실행합니다.
```
mini:~ user$ cd libpam-google-authenticator-1.0
mini:libpam-google-authenticator-1.0 user$ sudo make install
mini:libpam-google-authenticator-1.0 user$ sudo cp pam_google_authenticator.so /usr/lib/pam
```

## 3. SSH설정 
두 파일의 내용을 설정합니다. (sudo로 합니다)

`/etc/pam.d/sshd` 파일
  1. 파일을 먼저 복사해서 백업을 합니다. (잘못 될경우 대비)
  2. 마지막에 다음과 같이 추가합니다. `auth       required       pam_google_authenticator.so`

`/etc/sshd_config` 파일
  1. 파일을 먼저 복사해서 백업을 합니다. (잘못 될경우 대비)
  2. 내용중 `#ChallengeResponseAuthentication yes`을 `ChallengeResponseAuthentication yes`로 수정합니다.(주석 제거)

## 4. google-authenticator 설정
google-authenticator을 실행하면 다음과 같이 물어보니 원하는 설정으로 저장합니다. 
```
mini:~ user$ google-authenticator 

Do you want authentication tokens to be time-based (y/n) y
https://www.google.com/chart?chs=200x200&chld=M|0&cht=qr&chl=otpauth://totp/user@mini.local%3Fsecret%3DABCDEFGHIJKLMNOP
Your new secret key is: ABCDEFGHIJKLMNOP 
Your verification code is 000000
Your emergency scratch codes are:
  00000000
  00000000
  00000000
  00000000
  00000000

Do you want me to update your "/Users/user/.google_authenticator" file (y/n) y

Do you want to disallow multiple uses of the same authentication
token? This restricts you to one login about every 30s, but it increases
your chances to notice or even prevent man-in-the-middle attacks (y/n) y

By default, tokens are good for 30 seconds and in order to compensate for
possible time-skew between the client and the server, we allow an extra
token before and after the current time. If you experience problems with poor
time synchronization, you can increase the window from its default
size of 1:30min to about 4min. Do you want to do so (y/n) y

If the computer that you are logging into isn't hardened against brute-force
login attempts, you can enable rate-limiting for the authentication module.
By default, this limits attackers to no more than 3 login attempts every 30s.
Do you want to enable rate-limiting (y/n) y
mini:~ user$ 
```

## 5. SSH 재시작
```
mini:~ user$ sudo launchctl unload  /System/Library/LaunchDaemons/ssh.plist
mini:~ user$ sudo launchctl load  /System/Library/LaunchDaemons/ssh.plist
mini:~ suer$ 
```

## 6. Google Authenticator 앱
1. 항목 추가 합니다. 

  ![img_0257](https://f.cloud.github.com/assets/581101/1981306/7d087616-83d5-11e3-9819-c90b2663466d.PNG)
2. `직접 입력`을 선택합니다.

  ![img_0258](https://f.cloud.github.com/assets/581101/1981310/970e75e2-83d5-11e3-9622-3568fd0f4600.PNG)
3. `키`항목에 google-authenticator설정할때 나온 비밀 키를 넣습니다.
예) Your new secret key is: `ABCDEFGHIJKLMNOP`

## 7. 테스트
```
MacBook-Pro:~ user$ ssh 10.0.0.6
Password:
Verification code: 
Last login: Wed Jan 22 19:57:39 2014 from 10.0.0.114
mini:~ user$ 
```

----
http://www.howtogeek.com/121650/how-to-secure-ssh-with-google-authenticators-two-factor-authentication/