<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>미션 브릿지: 스몰 스텝 챌린지</title>
    <!-- Tailwind CSS CDN 로드 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Inter 폰트 사용 설정 -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8;
        }
        .mission-card {
            transition: all 0.3s ease;
        }
        .mission-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
    </style>
</head>
<body class="p-4 sm:p-8">

    <div id="app" class="max-w-4xl mx-auto bg-white p-6 md:p-10 rounded-xl shadow-2xl">
        <header class="text-center mb-10">
            <h1 class="text-4xl font-extrabold text-blue-700">
                <span class="mr-2">🌉</span> 미션 브릿지
            </h1>
            <p class="text-lg text-gray-600 mt-2">
                작은 성공들이 당신을 세상으로 이어줍니다
            </p>
        </header>

        <!-- 로딩 및 오류 메시지 -->
        <div id="message-area" class="text-center mb-6"></div>

        <!-- 사용자 ID 표시 (멀티 유저 식별용) -->
        <div class="bg-blue-50 p-3 rounded-lg text-sm text-blue-800 mb-6 border border-blue-200">
            <p><span class="font-semibold">현재 사용자 ID (공유 가능):</span> <span id="user-id-display" class="font-mono text-xs break-all">로딩 중...</span></p>
        </div>

        <!-- 오늘의 미션 섹션 -->
        <section id="missions-container" class="space-y-6">
            <h2 class="text-2xl font-bold text-gray-800 border-b pb-3 mb-5">
                🗓️ 오늘의 스몰 스텝 챌린지
            </h2>
            <!-- 미션 목록이 여기에 동적으로 로드됩니다 -->
        </section>

        <!-- 익명 인증 피드 섹션 (간단 버전) -->
        <section id="feed-container" class="mt-12 pt-8 border-t border-gray-200">
            <h2 class="text-2xl font-bold text-gray-800 border-b pb-3 mb-5">
                📢 익명 성공 피드
            </h2>
            <div id="feed-list" class="space-y-4">
                <p class="text-gray-500">피드를 불러오는 중...</p>
            </div>
        </section>
    </div>

    <!-- Firebase SDK 로드 -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, getDoc, setDoc, onSnapshot, collection, query, limit, orderBy, updateDoc, addDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        
        // 전역 변수 설정
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let app, db, auth, userId = null;
        let isAuthReady = false;

        const messageArea = document.getElementById('message-area');
        const userIdDisplay = document.getElementById('user-id-display');
        const missionsContainer = document.getElementById('missions-container');
        const feedList = document.getElementById('feed-list');

        // 미션 데이터 풀
        const MISSION_POOL = [
            { id: 1, text: "창문을 5분간 열고 환기하기", difficulty: "쉬움", category: "일상", points: 10 },
            { id: 2, text: "관심 분야의 온라인 뉴스 기사 제목 3개 읽기", difficulty: "쉬움", category: "공부", points: 10 },
            { id: 3, text: "따뜻한 물 한 잔 마시고 스트레칭 5분 하기", difficulty: "쉬움", category: "일상", points: 10 },
            { id: 4, text: "온라인 스터디/모임 모집글 하나 확인하기", difficulty: "보통", category: "소셜", points: 20 },
            { id: 5, text: "책상 위 한 곳을 10분간 정리하기", difficulty: "보통", category: "일상", points: 20 },
            { id: 6, text: "이력서에 들어갈 키워드 3가지 검색해보기", difficulty: "보통", category: "취업", points: 20 },
            { id: 7, text: "가족이나 친구에게 '잘 지내냐' 안부 문자 보내기", difficulty: "어려움", category: "소셜", points: 30 },
            { id: 8, text: "관심 기업의 채용 공고를 1개 자세히 분석하기", difficulty: "어려움", category: "취업", points: 30 },
            { id: 9, text: "전문 분야 유튜브 영상 10분 시청하고 3줄 요약하기", difficulty: "어려움", category: "공부", points: 30 },
        ];

        // 헬퍼 함수: 오늘의 미션 3개 랜덤 선택
        const selectDailyMissions = () => {
            // 난이도별로 그룹화
            const easy = MISSION_POOL.filter(m => m.difficulty === '쉬움');
            const normal = MISSION_POOL.filter(m => m.difficulty === '보통');
            const hard = MISSION_POOL.filter(m => m.difficulty === '어려움');

            // 각 난이도에서 1개씩 선택
            const selectedMissions = [
                easy[Math.floor(Math.random() * easy.length)],
                normal[Math.floor(Math.random() * normal.length)],
                hard[Math.floor(Math.random() * hard.length)]
            ].filter(m => m); // 유효한 미션만 포함

            // Firestore에 저장할 때 사용할 key를 부여
            return selectedMissions.map((m, index) => ({
                ...m,
                key: `mission_${m.id}_${index}`, // Firestore Key
                isCompleted: false, // 사용자 상태
                date: new Date().toISOString().split('T')[0] // 오늘 날짜
            }));
        };

        // UI에 메시지를 표시하는 함수 (alert 대신 사용)
        const showMessage = (text, type = 'info') => {
            let bgColor, textColor;
            if (type === 'success') {
                bgColor = 'bg-green-100';
                textColor = 'text-green-800';
            } else if (type === 'error') {
                bgColor = 'bg-red-100';
                textColor = 'text-red-800';
            } else { // info
                bgColor = 'bg-blue-100';
                textColor = 'text-blue-800';
            }
            messageArea.innerHTML = `
                <div class="p-3 rounded-lg ${bgColor} ${textColor} font-medium">
                    ${text}
                </div>
            `;
            // 5초 후 메시지 제거
            setTimeout(() => {
                messageArea.innerHTML = '';
            }, 5000);
        };

        // Firebase 초기화 및 인증
        const initFirebase = async () => {
            try {
                if (Object.keys(firebaseConfig).length === 0) {
                    console.error("Firebase Config is missing.");
                    showMessage("앱 설정 정보가 부족하여 데이터베이스를 사용할 수 없습니다.", 'error');
                    return;
                }
                
                app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);

                // 1. 인증 상태 변경 리스너 설정
                onAuthStateChanged(auth, (user) => {
                    if (db) { // DB가 초기화되었는지 확인
                        if (user) {
                            userId = user.uid;
                            userIdDisplay.textContent = userId;
                            isAuthReady = true;
                            console.log("Firebase Auth Ready. User ID:", userId);
                            
                            // 인증 완료 후 데이터 로드 및 리스너 설정
                            loadUserMissions();
                            setupFeedListener();

                        } else {
                            // 인증이 완료되지 않았거나 로그아웃 상태일 때의 비상 경로
                            isAuthReady = true; 
                            userId = crypto.randomUUID(); // 임시 ID 사용
                            userIdDisplay.textContent = userId + " (익명 모드)";
                            console.log("No user signed in. Using temporary ID.");
                            // 이 경우, 권한 문제로 인해 Firestore 접근은 실패할 수 있습니다.
                        }
                    }
                });

                // 2. 초기 인증 시도 (Custom Token > 익명 로그인 순)
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }

            } catch (error) {
                console.error("Firebase 초기화 또는 인증 오류:", error);
                showMessage("Firebase 초기화 중 오류가 발생했습니다. 콘솔을 확인해주세요.", 'error');
            }
        };

        // 오늘의 미션 로드 및 저장
        const loadUserMissions = async () => {
            if (!isAuthReady || !userId || !db) return;

            const today = new Date().toISOString().split('T')[0];
            const docRef = doc(db, `artifacts/${appId}/users/${userId}/missions`, today);

            try {
                // 문서가 있는지 확인 (권한 문제 해결을 위해 onSnapshot보다 먼저 시도)
                const docSnap = await getDoc(docRef);

                if (docSnap.exists()) {
                    // 이미 오늘의 미션이 저장되어 있으면 불러옵니다.
                    renderMissions(docSnap.data().dailyMissions);
                } else {
                    // 없으면 새 미션을 생성하고 저장합니다.
                    const newMissions = selectDailyMissions();
                    await setDoc(docRef, { 
                        dailyMissions: newMissions,
                        createdAt: new Date()
                    });
                    renderMissions(newMissions);
                    showMessage("오늘의 새로운 미션이 도착했습니다!", 'info');
                }

                // 실시간 리스너 설정 (선택 사항: 다른 장치에서의 변경 사항 반영)
                onSnapshot(docRef, (doc) => {
                    if (doc.exists()) {
                        renderMissions(doc.data().dailyMissions);
                    }
                }, (error) => {
                    console.error("미션 데이터 실시간 리스너 오류:", error);
                });

            } catch (error) {
                console.error("미션 로드/저장 오류:", error);
                showMessage("미션 데이터를 불러오는 데 실패했습니다. (권한 오류)", 'error');
            }
        };

        // 미션 완료 처리
        const completeMission = async (missionKey) => {
            if (!isAuthReady || !userId || !db) {
                showMessage("로그인 상태를 확인 중입니다. 잠시 후 다시 시도해주세요.", 'error');
                return;
            }

            const today = new Date().toISOString().split('T')[0];
            const docRef = doc(db, `artifacts/${appId}/users/${userId}/missions`, today);

            try {
                const docSnap = await getDoc(docRef);
                if (docSnap.exists()) {
                    const missions = docSnap.data().dailyMissions;
                    let completedMission = null;

                    const updatedMissions = missions.map(m => {
                        if (m.key === missionKey && !m.isCompleted) {
                            completedMission = m;
                            return { ...m, isCompleted: true, completedAt: new Date() };
                        }
                        return m;
                    });

                    // 미션 완료 상태 업데이트
                    await updateDoc(docRef, { dailyMissions: updatedMissions });
                    
                    if (completedMission) {
                        showMessage(`🎉 ${completedMission.text} 성공! ${completedMission.points} 브릿지 포인트를 획득했습니다.`, 'success');
                        
                        // 익명 피드에 성공 기록 남기기 (공개 데이터)
                        await postToFeed(completedMission);
                    }
                }
            } catch (error) {
                console.error("미션 완료 처리 오류:", error);
                showMessage("미션 완료 처리에 실패했습니다. 콘솔을 확인해주세요.", 'error');
            }
        };

        // 익명 피드에 포스트 추가
        const postToFeed = async (mission) => {
            const feedCollectionRef = collection(db, `artifacts/${appId}/public/data/feed`);
            const feedPost = {
                missionText: mission.text,
                missionDifficulty: mission.difficulty,
                missionPoints: mission.points,
                userId: userId,
                postedAt: new Date(),
                // 익명성 유지를 위해 사용자 ID의 마지막 4자리만 표시
                displayId: "Anon-" + userId.slice(-4) 
            };
            try {
                // setDoc 대신 addDoc을 사용하여 새 문서를 더 명확하게 추가합니다.
                await addDoc(feedCollectionRef, feedPost);
            } catch (error) {
                console.error("피드 포스트 오류:", error);
            }
        };

        // 익명 피드 실시간 리스너 설정
        const setupFeedListener = () => {
            if (!db) return;

            const feedCollectionRef = collection(db, `artifacts/${appId}/public/data/feed`);
            // 최신 10개만 불러오도록 쿼리 설정
            // Note: Canvas 환경에서 orderBy는 index 오류를 일으킬 수 있지만, 기본적으로 제공되는 인덱스가 있다고 가정합니다.
            const q = query(feedCollectionRef, orderBy("postedAt", "desc"), limit(10));

            onSnapshot(q, (snapshot) => {
                const posts = [];
                snapshot.forEach(doc => {
                    // Firestore Timestamp 객체를 JS Date 객체로 변환
                    const data = doc.data();
                    posts.push({ id: doc.id, ...data });
                });
                renderFeed(posts);
            }, (error) => {
                console.error("피드 리스너 오류:", error);
                feedList.innerHTML = '<p class="text-red-500">피드를 불러오는 중 오류가 발생했습니다. (권한 오류)</p>';
            });
        };

        // 미션 UI 렌더링
        const renderMissions = (missions) => {
            missionsContainer.innerHTML = `
                <h2 class="text-2xl font-bold text-gray-800 border-b pb-3 mb-5">
                    🗓️ 오늘의 스몰 스텝 챌린지
                </h2>
            `;
            
            if (missions.length === 0) {
                missionsContainer.innerHTML += '<p class="text-gray-500">오늘의 미션 데이터가 없습니다.</p>';
                return;
            }

            missions.forEach(m => {
                const isCompleted = m.isCompleted;
                const difficultyColor = {
                    "쉬움": "text-green-600 bg-green-100",
                    "보통": "text-yellow-600 bg-yellow-100",
                    "어려움": "text-red-600 bg-red-100"
                }[m.difficulty];
                
                missionsContainer.innerHTML += `
                    <div id="mission-${m.key}" class="mission-card flex items-center justify-between p-5 rounded-xl shadow-lg ${isCompleted ? 'bg-green-50 border-2 border-green-300' : 'bg-white border border-gray-200'}">
                        <div class="flex-grow">
                            <span class="text-sm font-semibold p-1 px-2 rounded ${difficultyColor}">${m.difficulty}</span>
                            <p class="text-lg font-medium text-gray-800 mt-2 ${isCompleted ? 'line-through text-gray-500' : ''}">
                                ${m.text}
                            </p>
                            <span class="text-xs text-blue-500 mt-1 block">카테고리: ${m.category} | 포인트: ${m.points}P</span>
                        </div>
                        
                        <button 
                            id="btn-complete-${m.key}"
                            data-key="${m.key}"
                            class="ml-4 py-2 px-4 rounded-lg font-semibold transition duration-200 shadow-md
                                ${isCompleted 
                                    ? 'bg-green-500 hover:bg-green-600 text-white cursor-default opacity-80' 
                                    : 'bg-blue-600 hover:bg-blue-700 text-white'}"
                            ${isCompleted ? 'disabled' : ''}
                            onclick="window.completeMissionHandler(event)"
                        >
                            ${isCompleted ? '✅ 완료됨' : '미션 인증하기'}
                        </button>
                    </div>
                `;
            });

            // 전역 이벤트 핸들러 등록 (HTML에서 직접 호출하기 위함)
            window.completeMissionHandler = (event) => {
                const key = event.currentTarget.getAttribute('data-key');
                completeMission(key);
            };
        };

        // 피드 UI 렌더링
        const renderFeed = (posts) => {
            feedList.innerHTML = ''; // 기존 목록 초기화
            if (posts.length === 0) {
                feedList.innerHTML = '<p class="text-gray-500">아직 아무도 미션을 성공하지 못했어요!</p>';
                return;
            }

            posts.forEach(post => {
                // post.postedAt은 Firestore Timestamp이므로 .toDate()를 사용하여 변환
                const timeAgo = post.postedAt ? new Date(post.postedAt.toDate()).toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' }) : '방금 전';

                feedList.innerHTML += `
                    <div class="bg-gray-50 p-4 rounded-lg border border-gray-200 shadow-sm">
                        <p class="text-sm font-semibold text-gray-700 mb-1">
                            <span class="font-mono text-xs text-pink-500 mr-2">${post.displayId}</span>님이 미션을 성공했어요!
                        </p>
                        <p class="text-base text-gray-900 leading-snug">
                            "**${post.missionText}**" (${post.missionPoints}P 획득)
                        </p>
                        <p class="text-xs text-gray-400 mt-2 text-right">${timeAgo}</p>
                    </div>
                `;
            });
        };

        // 앱 시작
        initFirebase();
    </script>
</body>
</html>
