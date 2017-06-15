2017 한양대학교 ERICA캠퍼스 오픈SW의 개발

기말 ASSIGNMENT PROJECT : 테트리스 

2016003309 권혁진


------------------------------
![](https://github.com/KimKwon/tetrisKHJ/blob/master/menu.png)


* 이 게임은 기본적인 테트리스입니다.


* 파이썬 기반으로 작동하며, 간단한 사용법이 특징입니다.
------------------------------


# 기본 기능 설명


기본적인 기능은 일반적인 테트리스와 동일합니다.

![](https://github.com/KimKwon/tetrisKHJ/blob/master/play.png)


상단에서 랜덤의 블록이 내려오며, 사용자의 조작을 통해 블록의 방향(상하좌우)을 변경할 수 있습니다.

한 줄이 완성되면 한 줄이 지워지며, 점수가 1점 추가됩니다.

더 이상 블록이 내려올 수 없다면 게임이 종료됩니다. 

![](https://github.com/KimKwon/tetrisKHJ/blob/master/over.png)

----
# 조작법 : 
* UP : 블록의 방향을 바꿉니다.

* DOWN : 블록을 빠르게 하강시킵니다.

* LEFT : 블록을 왼쪽으로 이동시킵니다.

* RIGHT : 블록을 오른쪽으로 이동시킵니다.

* R: 궁극기 스킬을 사용합니다.

* P : 게임을 일시정지합니다.

* ESC : 게임을 종료합니다.


# 부가적인 기능 설명

* 배경음악을 추가하였습니다.
* 게임을 시작하기 전 메뉴를 만들었습니다.

![](https://github.com/KimKwon/tetrisKHJ/blob/master/menu.png)

* 난이도를 설정할 수 있습니다.

![](https://github.com/KimKwon/tetrisKHJ/blob/master/difficulty.png)


* 캐릭터를 고를 수 있습니다. ( 나루토, 겐지 )

![](https://github.com/KimKwon/tetrisKHJ/blob/master/character.png)


* 궁극기 스킬을 사용할 수 있으며, 궁극기를 사용하면 보드판 내의 모든 블록이 사라집니다.


![](https://github.com/KimKwon/tetrisKHJ/blob/master/ulti.png)



# 알고리즘

1. 게임의 loop가 돌아가는 동안 계속해서 랜덤의 블록을 내보낸다.
2. 블록이 일정 위치에 도착했을 때, 특정 라인에 'blank' 가 없다면, 그 라인을 지운다.
3. 지운 라인 위에 있는 모든 블록 들을 내려당긴다.
4. 더 이상 블록이 내려올 수 없다면 게임의 loop를 종료시킨다.


# 구현방법

### 궁극기
- 점수가 10점이 오를 때마다 궁극기 사용 변수를 활성화시킨다.
- R버튼을 누르면 궁극기 메소드를 실행시킨다.
- 메소드가 실행되면 보드판에 있는 모든 블록을 blank로 전환시킨다.


` 

def ultimateSkill(self,board):
        usingUlti = BIGFONT.render(
            "BLOCK CRASH",
            1,

            (255,255,255))
        imgNum = 'char'+charNum+'.jpg'
        imgSURF = pygame.image.load(imgNum).convert()


        DISPLAYSURF.blit(imgSURF,(int(self.WINDOWWIDTH/2)-300,int(self.WINDOWHEIGHT/2)-40))
        effectSound = pygame.mixer.Sound('effect'+soundNum+'.wav')
        pygame.mixer.Sound.play(effectSound)


        if self.score is not 0 and self.score is not 100:
            DISPLAYSURF.blit(usingUlti,(int(self.WINDOWWIDTH/2)-380,int(self.WINDOWHEIGHT/2)-40))
            for y in range(self.BOARDHEIGHT):
                for x in range(self.BOARDWIDTH):
                    board[x][y] = self.BLANK
            return 1

        else:
            return 0`







