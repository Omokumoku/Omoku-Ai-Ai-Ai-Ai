--!optimize 2
-- ==========================================
-- 평가표와 패턴 분류는 Rapfi (https://github.com/dhbloo/rapfi, GPL-3.0)의
-- 고전 평가 방식을 Luau로 옮긴 것. 값은 model210901.bin의 렌주 흑/백 표.
-- (Rapfi의 신경망(NNUE) 평가와 탐색기 전체는 포함하지 않음)
-- ==========================================
local bootGui, bootLabel
pcall(function()
local gui = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")
bootGui = Instance.new("ScreenGui")
bootGui.Name, bootGui.ResetOnSpawn, bootGui.DisplayOrder = "GomokuBoot", false, 10000
bootLabel = Instance.new("TextLabel")
bootLabel.Position, bootLabel.Size = UDim2.new(0.1, 0, 0, 8), UDim2.new(0.8, 0, 0, 44)
bootLabel.BackgroundColor3, bootLabel.TextColor3 = Color3.fromRGB(30, 30, 36), Color3.fromRGB(255, 255, 255)
bootLabel.Font, bootLabel.TextSize, bootLabel.TextWrapped = Enum.Font.GothamBold, 12, true
bootLabel.Text = "오목 AI v7.4 불러오는 중..."
bootLabel.Parent = bootGui
bootGui.Parent = gui
end)
local bootFailed = false
local function report(message)
bootFailed = true
warn("[오목 AI] " .. message)
if bootLabel then
bootLabel.Size = UDim2.new(0.8, 0, 0, 90)
bootLabel.TextColor3 = Color3.fromRGB(255, 130, 130)
bootLabel.Text = string.sub(message, 1, 300)
end
end
task.wait()
local mainOk, mainError = xpcall(function()
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local playerGui = Players.LocalPlayer:WaitForChild("PlayerGui")
local BOARD_SIZE = 15
local BASE_WIDTH = 300
local EXPANDED_SIZE = UDim2.new(0, BASE_WIDTH, 0, 275)
local board, cells, history = {}, {}, {}
local currentTurn, isGameOver, isMinimized = 1, false, false
local MODES = {
{name = "즉시", budget = 0.3, maxDepth = 12, color = Color3.fromRGB(60, 150, 110)},
{name = "보통", budget = 1.2, maxDepth = 20, color = Color3.fromRGB(130, 100, 210)},
{name = "강함", budget = 3, maxDepth = 26, color = Color3.fromRGB(110, 65, 190)},
{name = "기본", budget = 12, maxDepth = 30, color = Color3.fromRGB(85, 40, 155)},
{name = "공격", budget = 12, maxDepth = 30, style = "attack", color = Color3.fromRGB(190, 60, 70)},
{name = "방어", budget = 12, maxDepth = 30, style = "defense", color = Color3.fromRGB(45, 105, 175)},
}
local modeIndex = 4
local OPENING_BOOK_RAW = {
{
name = "1996 팀 세계선수권 · Ando Meritee vs Nara Hideki",
result = "흑 승 · 83수 · 사월(i11) 주형",
rule = "실전 참고",
moves = "h8 i9 g7 h9 g9 i7 i10 g10 f8 i8 j7 h10 j8 f10 f11 e9 e10 d8 c7 d9 e7 d6 d7 f7 g6 i6 i5 g5 f4 h4 e4 d5 g8 c4 j4 h6 e5 e6 b3 l9 k9 i12 h11 g11 h12 j9 k10 l8 l10 k11 j5 j6 k6 l5 l7 m8 h3 i4 i3 g3 j10 m10 g13 i11 f13 e13 f12 e14 m11 n12 d3 f5 e3 c3 e11 h14 d11 f9 c11 b11 c9 d10 c10"
},
{
name = "미카미배 19기 · Kamiya Shunsuke vs Okabe Hiroshi",
result = "무승부 · 57수 · 야마구치 룰",
rule = "Yamaguchi 참고",
moves = "h8 h9 i7 g9 g8 f8 i9 i8 g10 g7 e7 e9 d10 g6 f9 e10 h6 g5 g4 h5 f5 e8 f7 f11 e6 h3 e11 d7 g12 h12 g11 g13 i11 j8 h11 i10 k6 j6 j5 m8 l8 j10 j11 k11 k10 l9 i6 h7 m9 d5 d6 b7 b8 c9 c6 b6 e13"
},
{
name = "화월 (Kagetsu)",
result = "흑 승 · 20수",
rule = "오프닝 참고",
moves = "h8 h9 i9 g8 i7 j6 j8 k8 g7 f6 g9 g10 i8 f8 i10 i11 h10 h11 j9 k10"
},
{
name = "포월 (Ho-getsu)",
result = "백 승 · 20수",
rule = "오프닝 참고",
moves = "h8 i9 i8 g7 g9 f10 h10 i11 g8 f8 f9 e10 h7 h6 i7 j7 j8 k8 f7 e7"
},
{
name = "Taraguchi-10 실전 기보",
result = "백 승 · 20수",
rule = "Taraguchi-10 참고",
moves = "h8 h9 g9 i7 f8 i8 g8 e8 f9 f7 e6 g7 d7 g6 h6 h7 i6 j5 j6 k6"
}
}
local RAPFI_PACKED = [[
&K&B&K&L&K&L&L&J&K&M&F&N&h()&=&.&3&.&E&:&A&?&;%y&L&8'4&M&J&J&H&G&D&G&J&E&M&r(k&I&H&F&F&H&I&M&F&S'2(t&J&I&K&K&J&N&K&T'$(;&H&K&I&M&L&N&c'3(S&K&M&M&Q&V&o'9(Q&M&P&H&E&s'$(A&L&L&X&['*(b&2&''f'(($%y'f&i't&,
%p(&&''$&M&M&d&8&M&8_2#)&M_3#$&(&5&,&C&8&C&*&'&C&T&-&x&p&5&A&;&B&=&$&M&>&&&U&L&R&6&I&V&I%_&I&5&n&P&d&S&8&M&6&a&b&m%p&>&P&H&U&[&8&9&M&6&l&M&^&j&n&6&L&.&I&-&I&d&X&6&d&U&M&.&d&b&>&8&O_4#u&I&K&A&>&E&M&C&Z
&_(g&L&H&E&H&C&J&T&M&d'5)$&E&G&C&G&F&P&S&`'9(e&H&L&L&L&P&P&m'((E&N&L&O&R&W&x'.(;&M&R&Y&a'&''(4&M&T&[&j',(p&B&,($&p'[%R(0&H'T&,%m'w&C&g&M&K&G&E&G&E&I&W&M&h'4(t&E&G&G&K&H&X&X&d'9(i&F&K&N&O&X&W&y'A(Y&O&L
&O&a&c'+'1(9&B&V&`&m'.'*'x&O&[&k&q'M)$&I&>(D'4($%t(/&N'+&4%p(3%c&[&M&G&J&G&J&J&Y&c&k'<(D&M&M&W&Q&`&i&o'M(O&F&U&Q&d&o'1';(F&M&[&m&r'4'D(/&T&a&p&x'A(i&Z&P(1'/(/&=(8&d'j&D&>'o%h&j&M&F&L&Y&W&c&w'5':'w&U&Y
&R&k&z'B'V'r&X&^&_&v'@':'E&Y&r&q'0'1(X&b&O(6&R'a&H(&&P',&<&$'I%a&f&M&Y&Z&N&r'-'?'B'g&U&i&n&j'P'#'M&^&k'3'7'6(6&L&I(*'-'/&P'q&e'0&C&1'C%n&Y&M&l&s&l&m'I&O'/&g&q'B'@'*(=&G&H'h&e'L&e't&m'.&N&8'K&6&F&M&W&p
'''%'E(>&T&h(('#'b&P'f&z'T&C&.'i%v&X&M&X&@&P&q&w&D&P&A''&U&N&u&H&8&M&k&`&w&o&9&@&q&d&d&M&F&d&x&O&T&M&M&9_4'8_F#$_2(R_6#$&;_K#J_I#$%t&3&-%y%p&1&F%u&#&N&M&^&@&O&K%k&7&Q&O&H&Q&S&J&%&;&7&O&@&B&Z&Z&F&i&H&A
&?&J&E&@&g&M&d&(%p&d&1&U_2)k&>&R&4&k&[_2)u&,&%&?&M&b&M&/_<#s&4&H&^&<&a&*&?&8_2$f&>&+&.&S&>&j&O&F&d&G&O&V&g&3&N&M&X&M&8&?&%&T&6&M_2#?&p&e&`_3*^&A&(&`&8&d&M&:_3#[&c_8#g&(&<&P&O&Q&c&-&E&n&z&&&4&Z&J&Y&K&I
&X&8&8&2&j&l&i&l&9&M&8&U&F&8_2#[&R&>&o&6&d&G&9&M&>&M&J_;$H&>&X_2&T&k&M&6&8&Y&j&C_2#2&5_5#9&9&d_2#$_A&V_6&X_6#=&0&8&-_2,E_7#$&:&M&=_='%_@#$&G&d&M&/_3#`&d_2$Q&8_5%8_T#$&Z&N&G&I&;&F&K&>&:&_%y(7&L&G&C&B&M
&P&X&O&p''(l&E&E&C&M&D&M&G&h&p(=&G&J&R&O&P&K&q&v'l&A&S&K&X&U'(&s'y&`&W&_&L''&O'b&R&U&X&x&c(5&7%p'k&>'H%o'<%r&d&+&('>&7&`&M&K&H&F&J&G&L&Y&M&u''(k&D&H&L&M&M&_&V&w'5(g_2&4&P&_&S')'-(8&K&S&Q&b&R'4',(/&I&V
&W&Y'0&Y'b&X&c&l'*'-(j&F&;(5&N'D%m'x&8&c&A%h'@&%&D&M&E_2#Q&L&c&Q&u'1(7&H&O&N&P&[&['1'/(@&T&V&V&b&a'6'%'o&T&[&g&f'6'('`&V&a&g'1&n(M&B&-('&P'T&0'l&j'W&>&N'6&(&T&M&a&M&T&M&X&_'6&['L&Q&X&R&U&j'*&s'6&O&_&[
&R':&Q'C&W&n&l'<'%(%&Q&G'a&b'0&?'d&O'$&_&C'5&T&N&M&M&[&Q&c&_'(&q'N&T&U&w&b'D&r&p&g&b&g'>&s'z&W&D'V&@&r&;'A&E&y&@&2&p&(&9&M&O&Y&L&Y'1&^&k&^&d&['G&_'R&3&A'F&`&k&B')&*&m&`%z&l&9&N&M&c&i&b'.'$'o&>&/'n&w'/
&;'%&P&w&S&@'1&$&a&M&D&=&U&8%r&8&N&A&J&0&L&[_2'u%z&K&N&q&=&+&q&6_2%E&D&R&c&f_4'7&J&L&K&I&F&O&b&W'''2(?&I&K&L&J&M&_&l'%'<(:&K&P&K&R&g&q'3'E's&A&H&U&d&m'9'('N&3&T&`&u'2&m'I&Y&j&z'5'4(W&i&K(=&r':&%'y&F&l
&N&?'S%p&R_2#g&M&P&Q&Z&l&z'5(#&H&I&L&Q&X&e'3'9'c&F&N&S&Y&n'@'8'P&R&^&Y&h'<&n'6&U&^&l'+&y(@&D&G'w&M';&,(&&P&W&b&*'R&8&4_2#Z&N&M&Z&j'8'/&r&P&E&P&W&m'C'5'2&C&W&h&X'4&_&n&Y&e&i'1&w't&R&_'y&v'8&8'Z&E&_&R&Q
'3&2&M&M&3&1&P&U&['<&S&v&2&T&f&R'3&c&c&d&`')'N&r'z&Q&U'h&s'%&F'W&U&_&l&C'._2%A&*&b&[&B')&B&>&h&c&_'<&W'H&M&M'N&>&B&D'D&/&K&q&=&R_2,S&h&_&m'/&x'f&9&<'e&O'3&+'_&f&g&8&D'.&*_3/%&i&V&J%n&M&R&C&A&I&P_2+r&C
&?&%&2&3&8_2.#&M&:&^&`_7,)&N&Q&J&S&^&j','*'q&O&N&S&`&d&k'-'K'f&H&Y&_&Z&o'B')'i&V&b&g')'I'?'X&[&b&m'3'*(H&U&S'^&o'.&v'n&D&v&R&M'>&?&S&M&S&I&M&V&_&_'2&t'.&H&R&T&O&O'=&k'@&L&[&O&S'C')'0&g&c&`'5'%'o&J&^'a
&R'$&:'l&:&s&`&@'2&4&8&M&5&H&L&S&k'4&p'$&U&a&T&Q'G&u',&n&U'0'?&k'S&W&4'Y&S'0&['W&3'%&`&?&k&2_21^&d&q&v'5'<&o&o&_'''@&o'@&M&d'M&M&c&9'@&%&b&7&Q''_2/t&i'#&w'&')'l&C&O'f&g'?&V'Q&['1&D&a'5&2&@&M&[&7&d&V&8
&;&e&E&^&W&Y&u&.&9&M&N&c&N&[&J&4&M&7&7&M&0&E&S&n_5.$&X&A&O&U&i&M'$&o&H&E&B&V&A'$'/&b&x&?&Y&<&u'(&[&l&P&a&U'$&S'P&l&l'4&e&k&V'('-&M&K&^&.&8&c&M&A&3&[&C&r'4'&''&M&b&A&Y'*&H&i&Z&b&z'3&R'D&R&F'2&P&f&<'F&Y
&8&P&:&j_2#y&I&P&Y&_&Y&c&S&Z&K&v'4&d'>&b&O'#&B&U&-'T&A&d&l&d&w_2$:&u&Q&x'=&:'(&T'&'<&j&k&:':':&n&<&>&k%P_29W&A&r&5&a&P&M&A&g&;&Z&e_2#e&f&n&d&d&9_4'D&?&M&W_6/t&?&,&@&R&S'<&i&1&1&a&P&J',&f&I&T&T&['=&x'*
&C&K&z&b&M&G'-&_&d&Y&d_32*&/&[&[&J'%&V&[&x&h&o'L&k&k&W&G'4&K&d&U'@&W&:&`&o_30s&k&e&e'J&j'<&:&X':&x'$&l'D&^&f&1&L&1_2#T&n&>&W&d&J&F&A&e&1&K&>_3$4&H&7&F&M_2$Z_2#$&^_20s&Z_4#-&2&d&B&U&a&3&*&h&Y&Y'9&t&w&i
&8&v&_&M&J&k&8&M&Y_4#?&e&K&`'M&W')&>'%'G&j&q%g':&/&U&I&y&a_23d&q&,&F&8&6&A&j&O&8&7&m&<_2#G&b&L&M&-_5%:&E_82;&o&V&s&x&K&m&1&O'M&+&e&['+&S&7&1&L''_33k&I&i&H&:&s'#&[&[&T')&r_2;^&'&[&8&.&y&:&p_2#Q&V_23h_6
#^_3#,&J&:&:&9&M&4_43P_2&D&d&d_3*s_73[_;#$&__9#.&l_<#<&K&M&J&K_2#$&L&K&N&G&N&l(&_<#>&L&J&I&J&H&D&H&N&A&V&l(Y&G&H&G&J&K&I&Q&K&V')(J&J&L_2?8&O&L&W&z(<&I&L&N&O&O&Q&e')(N&N&H&Q&P&M&m&y(H&L&Q&Z&M&q',(.&Q&P
&Q&k'0(i&Z&F'N&P'_&?'H&,'`&l&;',&$&7_X4S_d#$&L&K&F&H&?&@&G&Q&E&`&f(H&G&G&F&G&E&K&T&N&h')(Q&D&F&I&I&M&W&S&h'0(Q&M&N&M&P&S&N&y'0(J&Q&K_2<g&u&w(2&D&R&[&M'$',(@&S&`&Y'%':)#&Q&L'`&5't&;'D&6'J'0%y&p&I&l_3AQ
&J&C&M&X&S&m'/(6&G&J&N&L_2<u&k'/(6_2&I&R&Z&^&y'*(,&J&O&S&V&^'''%(#&D_2=a'&&p'V&V&e&h&y'=(g&b&_'p&G'Y&U'g&8'6'5&q'>&(&W_4)U&Q&X&d&n'-(:&L&P&M&S&U&^'''('w&J&Q&V&P&e'-'-($&V&W&b&m'?'B(#&_&e&l'.'*(a&S&b'f
&d'q&l'`&0'c'3&e&g&K&Y&M&O&J&O&V&N&Y'%'('H&G&T&U&_&L'&&c'Z&_&Z&d&h'+&_'?&`&a&_'2',(G&D&`'3&J'*&R'P&?'$&f&f&u&m&d&M&K&n&U&U&j'4&T'C&M&[&Y&U'/&r'9&d&g&s'.&n'z&W&E'M&A''&h'+&,'0&t&.&P_2,X&^&c&i&y'$'#&g&l
&c&n'A'#(E&L&U'*&:'%&A'>&9&y'E&<&__2;X&e&c&l'@')(J&j&['F&C'W&O'M&Q'?'O&T'<&<&h&M&1&3&i&A'&%s&V&5&u&M&=&b_3<j&f&+&>_5;8&;&k_K::d6#$&D&H&D&?&J&C&6&b&;(8&K&H&G&G&M&R&[&X&x'((J&@&C&K&M&N&U&P&v&w(N_2H+&O&V
&Z&u&^('&R&X&V&b&P'6&b(3&U&O&Y&_&r&M'm&V&[&b',&k(O&G&;'9&+&u&3'0%Y&j&x&$&f&=&`_2,P&J&I&H&N&`&V&u'C(G&F_2#f&P&^&W'%')(B&M&P&N&S&U&V')')'q&L&U&Y&X&c'2&f'p&L&V&S&h'&&['h&X&[&a'1&i(b&b&A'e&.'H&7'K%e'8'+%r
'7&4&X&M_2>S&M&U&Z&[''&p(%&Q&R&O&Y&Z&V'1&i'd&V&X&Y&T&V'3&o'V&U&T&U&Y'(&k'A&c&Y&^'8&u(@&U&6'D%j'<&='G&1'9'0%q'&&0&__2--&P&`&Q&b'#&Z'7&Q&N&V&C&R&w&X&r&N&S&L&`'2&g'6&e&Y&R'8&Z(*&A&-'C%P'#&4')&4&n&o&%&G&:
&Z&M&D&T&V&a&a&k&S')&R&G&P&C&q&B&a&f&Q&U'>&G'd&9&Q'H&a&e&:&c&F&X&K&L&i_25M&K&Y&R&b&i%U&l&h&H&g&t&[&w&B&A'4&@&c&8'3&*'@&E&F_3EJ&g&[&E'7&?('&K&='M&1&x&7&Q%j':&E&4'(&)&.&M&>&F&=&H&M&9&2&X&u&:&O_33:&7&N&h
&e&&&o_3'+&e&V_9'7&L&I&>&Q&^&V&y'/'k&N_2%`&S&^&e'$'7'c&J&Q&M&S&_&f'-'8'B&9&?&U&W&i'3'*';&&&T&`&`''&u'#&Z&`&q'7',(M&X&M(.&''X&L'j&-&f'7&-'+%d&j&M&N&S&N&T&V&[&g'*&v'X&M&J&O&Y&Q&e'*&y'C&C&M&P&K&^'/&d&m&J
&W&O&Y'(&N'(&c&_&e'9',()&?&1'^&+'F&K'L&/&k'F&'',&5&[&M&C&J&J&T&N&W'&&Q&c&3&F&I&A&P&y&W&m_2A;&F'%&G&A&[&M&W',&i(#&5&<'R&%&b&@'E&('.&y&>&g_2$s%i&-&:&4&S&y&o&Y&)&D&M&Y'%&R&R&Y&K&T'3'$'`&/&D';%u''&I'=&N&l
&i&M&j_2.u%t&?&@&M''&u&1&W&F&T&q&M'2&E&D&j&,&T&S&M&C&T&M&(&h&W&U&M&Z&K&S'4&J'g&0&7'I%s&_&8'$&2'-&w&V&s&G_2>D&:&%&G&p&I&f&4&W&z&l&m_2$1&X&P&b&M&D_3#,&M&^_86g&V&X&W&U&[&f&_'*&w'T&X&P&Q&b&U&O'-&a':&C&M&`
&R&X'1&e'.&U&Y&Y&a'2'&&w&g&V&_'?&Y(#&R&A'J&9':&?'0&1&x&u&1_2Im&M&S&J&Z&[&J&h&t&Z'E&/&A&R&?&D'+&B'+&N&W&<&W&z&W'+&d&T&D'<&^'?&8&S'0&+'*&@&[%b'/&X&1&f&a_2@k&<&G&$&Y&g&y&?&M&N&.&J&g&I'%&W&5&T'.&^'<&S&P'6
&A&H&t'(&v'#&O&Q&M_3IR&R&C&_&q&t&`&_&C&E'%'2'a&;&K'B&2&Q&D&w&4&c&F&Z&^'=_2%u&O&O'F'%'N&&&3'9&6'8&F&g&G'B&A&:&E_3DD&R&[&3&d&8&k&@&s&=&<_326&%&O&g&M&L_52?&b_7%S&:&M&D&C&O&L&S&G&5&8&6&P&9&D&C&I&d&&&M&J&3
&f&8&R&K&(&O&`&^&j&<&E&S&3&f&7''&S&8'+_49R&$%w&#&&&>&f'(&r&-&:&$&>&d&x&R&E&=&<&U&M&i&A&1&a&b&K&J&h&5&T&;_4S8&I&K&2&p&`'A&G&X&>&7&q&9'$&H&[&O&B&;&P&P&Y&d&X_4$:&[&K&F'9&N'*&'%Z&g&[&z&3')&6&g&O&:&S_3$X&+
&-&M&b&@&;&B&8_4>$&M&d&e_AKM%f&)&9%v&y&I&c%u&D&M&;&X&u&G&9&R&@&P&e')&s&0&S';&8&e'0&O&l&c&d_4%D&<&6&b&X&P&R&q&_&<&F&m&F&p&X&I',&u'#'/&b&S&b&m_3<N&M&c&<&O&r&A&s%t&)&r&Z&i'('X&>&M&W&?_40#&x&@&c&M&?&:&8&M
&U_4$1&b&E_A0F&J&*&J&r&;&p&b&_&I&e&Y&*&0&k&U&y&u&M';'*&U&X&j&A_3#?&`&3&C'#&f&K&`%u&D&3&o&v&a&,&`&S_2B$_2O7&M&=&K&M&a_8W;&f_B=N&k&M&O'0'&'-&5&.&Q&1&M&^&y&D&M&D&k_3?0&F&(&E&d&8&?&)&:&8&h_4#G&o&^_2WA_4>@
_B#$&R_m2n&L'1_5#+&*&1&__48L&2'''0_3'O&M%w&S'X&q_3#+&U'5_5#C'%&[_3C;_2Mt&y&i&H_3#+&p'.'='%_3#+&Z_3Cx_2#$&/&C&d_3BI&M&-&r'/_4Al&)&P's'3_3#+&u'u_6%_'8'$_4>c&d';'F_2ZM_2#;'X'n'L_3#+&w&t_2&[&P&M&M&@&D_2Dh
_3#e&a'%&i&@&e_2+s&V')&s&A&R&z&c&s&>&M&M''_2R3_3-c&x_2%y&j&^&M&t'%_2R'&l&c&t&Z&c&7&m&d&E&k_210_2'K&B&J_3:i&b&M&0&c&c&V&M&U&n&8&?&Z''')&6&&'C&D'6_2#[&g%X&M&M&m&l&c%w&r&Q&a&8''&`'&&e&e&G&l&2'0'''J'6'2&U
'I&K&^'E&M&M&z&D_2DG&e&M&R&U%z&M&6&F'2'3&`&W&y&x&W&(&c'M&e&E&V'3&D'7'&&M&M'?%[_2Dx&p&k&<&x&Y&M&.&h'(&`&v&n&R&c&F&b&i'0'.&u&K&m%v&^'*_2+9&B_23H&_&M&+&o&7&d&=&B'0'3&s&X'$'$&B&$&`'U&l&>&B':&/'Y_2L-'B$X&M
&M'6'2&f&5'2%Q&M%Z&g'8''&r&v&A'%%b&_'2'e'#')&3'n%U',_2$-&w%>_2$-&R&M&G&a%f&d&#&['9'6&i&Z&W'B&2&D&l'c_2U,(1%['Y&I_2&M%G&M&M'$&K&b&L&S&+&M%k'('$&w&M&i&@'/%p''&j',&i&i%t'G%d&z_20b&S%<_2#e&=&k%p&F%h&n%v&Z
'6'@&i&[&_'G%z&A&i'g&`&M&@()%G'T_2'A&t#T&M&M'A&8&t%>&`$T&h$h'('#'E&^&i%8't$l'(&q(D&d&f%,(Z$+&>_3'@_2#$%u&<&c_4-5%W&S'8&0_3#+%n%p'Y_4GJ&L_6-B&#'y_22i_3(g&?&l'+_4+c&Y'8_45J%r_2'+_3#$&E&D&M_2(;&M&M%[&#',
_4Eq&5&H'K'D_3#+&W_6ZN'&&z'#_4#+&W&F'H_4)W'.'2(9'U_3#+_23Q&M&X_3Y;&U_2Y,_3*Q&F'$&O&>&;&n&M%k&D'1&Q&?&-'6&U&)&$_2*M_2#C&K&8&M&J&v_2(W&L&(&i&Q_2.4&d&d&r&t'$&Z&k&s&M&E&)_2-__2^-&c&=&M&E_3-z&7&@&p&K&?&;'%
&9%v&C''&_&c&M'3&'&j%5_2$)%k_2$M&.&M%j&d&/&[&9&^%o'&&j&H&S'/&e'*&M'U&d'4&O'X&g&N_2#y&8_2#C&3&?&M&2&'&/&M&8&$&X&p&J&)&S&d&&&(&;'-&O&(&K'1&T&s_2Sh&D&-_2*#&?&d&<&c_2*A&q&W&M&O&'&R&d&k&Z&Z&g&i&-%u&p&;&P_2
%,%p_2W6&U&O&M&<_2O_&.&&&W&x_2d_&w%u&&&A'5&w&3&J'0&?'+&(_2''%2&M&M&v&-&M&G&A%b&k&0&S&?'%&x&*&2'(&)&p&l'W'C&J&E'X&/&D_2$-%m%A_2&c&O&M&'&1&3&m&*&3&F''&A%c&&'8&(&/&-'[&3%w&H'x&.&W%l&M&M&+%a_2$Q%t&M%n&/&1
&`&1&[&6&d&>&)%o&k&D&l&>'5&e&4&J'E%k&:%x_24C%R_2+3%p&M&4%z%s&d&-&:&0''&M%p&Y'2%a&>&@'a&a&2&*'x%_&c$k_2(I$>&M&M&h%N&n%8%T$x'&%:&`%r'D%u%o%C'd%P&o&.(/&0&2%L(Y$r&h''_61I&f_5^Y&;'+'=_43`&*&N'o&s_3#+';&n_5
#C'#'&_5al&r&f'&_42y&q'*'/'0_4/3_6/;&@&Q&m_26x_2'K&u'=_4)1&4&d's'6_3#+'S'B_6(w&y&w&&_3#+&v'-'I_45Q&t'9(='=_3#+'+_2)M&`_2.Q&_&j_2QI_2`B&G&Y'#&e&N&`&z&0&G&I'=&Z&Q&i'1&U'9_2.s_3#T&c&X&M&W_2'K&M&e&l&d&l&W
&M&n_2j+'$&o&n&1&f&n&N_2+)&?&3_2)?&F&a&8_2-N&M&B&T&t&Q&S&0&d&V&B&E'0';&R&B'@&C'._2'K&s_2.s'-&K&v&+&f&>&b&X&n&Q'3&`&Z&E',&Q'*&g'Q&h&t&5'Y&D&h'9_2&=_2)e&P&e&e&f&h&0&d&(&H'5&v&[&J&x&x&M&(&e'L&`&A&?'J&A'B
&u&M&M'/%c_2-K&P_2(U&;&M&%&[&v&d&d&b&6&e&^&g&s&t&s&V&E&z&A&f_2,+&`%z_23v&v&c&P&X&7&Q&M&E'3'A&i&V&`'#&`&'&`'O&n&=&M'R%v'K_229';$H_21+&o&i%j&e%4&M%V&e'+'F&p&l&9':%r&Y''('&w&h%v'q%O'3&i_2%K%7_2,5&J&M&C&C
%h&t%d&d'5'F&k&R&N'n%x&M&j(.&[&>&J(S%a',_2KL&G%P&M&M')&K&M&$&a%h&M&;'(&m')&G&H&1'$&5&z&[':&C&H%f'^%H'#_2RB&N%)_2&A&H&h&&&;&+&d%v&d'3'T&t&T&W'X&%&M&d(3&^&G&+(L%V'F%n_2#e#W&M&M'7%m'(%)&.$F'0$l''&h'n&J&H
%4(5$y'$&^(b&F&B%,)#$,&A_67Q&(&0'B_3;f&M%V&'(t&W_3#+%z&0)L_2Z#_22Q_6.1'I&L'*_48:&n&B(+'8_3#+'T&q(_'n_3#+%t_4/I_2(w&V'J_22a&M&M%`&9(`_4)s&A&R)N(;_44__2,Y_3#$'Q&I(._476&e&G)?'V_3#+'M'F)m(^_3#+&=_2+u&&%_
_2+u&8&t%t&4&+&y&#%k&&(-&T&#&D'v&P&+&/(j&n&^&U(t&`&P%m_2S8&%_31O&m%t&R&=&k&M&e&6'A&Z&Y&d'2&7'C&R't'6'@&N'x&_&0_2$M%z_24o&H&8&s&2&t&=&o&(%r&8'p&T&C&%'t&c&O&6(o'[&p'+(S&z&a$x_2.M$o&M&M'1%U'W%V'#%n'a%M&_
%g(W&E&V&%(P&5'H&a)>'O'[&_)?&k_37X&4%Y_2$M&?'#&H%Z&#&t&1&&&S'r&A%z&D'z%p%y&8(f&g%s&+(d&H&y&+_21m%6_2*M&`&e&>&O&/&l&$&h&H';&[%w&G'1&h',&g(.'g&D&1'i&Z&C_2+c%u%g_2#e&,&m&=%q&'&w%j&1&M($&U%n&:'n%z&-&A(j'S
&&&((`&V&z_2#?&$#w&M&M'9&5'O%u&0%A'K%A&h&<(X'$&'%<(R%['#&h)B'q&G&+)=&^&F&'&M&M%g%'_22I%m'.%b%R%c'B%I&/&K(e&D%i&J(v%s&,&+)U&R%h&F)^%n&U%^&M&M%S$R_2[p%n'&%>%v&''C%E&T&+'V&?%j%V((%T&k&0(h&`&8&/)'%^&;%u&M
&M%c_2%[&B%^'B%S%a%I'e%=&:&F(Z&K%s%z(m%V&;&3)M&u&,&+)_%g&W$b&M&M%A#/_21/%&(#$I%X$0(R#i&^%d)B%i%^$L)S$1&r&))l&H&/%0)v$<vw:k&E&I&G&J&G&J&I_2p?&S&P_3#%&Y&S&i&Z&q&`'-&j(e'X2',:&I&K_3#;_21K&Q_3#%&[&T&k&[&s
&a'/&k(g'Y2),;_G#;&M&M&O&N&W&R_3#%&_&U&m&^&u&b'1&l(i'Z2+,<&Q&O&Y&S_3#%&a&V&o&_&w&c'3&m(k'[2-,=&c&W_3#%&i&Z&w&c''&g';&q(s'a25,A_A#3_;#1&o&_'%&f'-&j'A&t(y'd2;,D'3&m';&q'O'#)/'k2I,K'C&u'W'')7'o2Q,O'm'1)K
'y2g,Y++(i4E-I=a2+_2r__2$k_C$U_G#;&O&N_C$q&S&P&[&T_3#%&c&W&q&`&y&d'5&n(m'^2/,>&e&X_3#%&k&[&y&d')&h'=&r(u'b27,B_A#3_;#1&q&`''&g'/&k'C&u)#'e2=,E'5&n'=&r'Q'$)1'l2K,L'E&v'Y'()9'p2S,P'o'2)M'z2i,Z+-(j4G-J=c
2,`w$k&Q&O_C$=&U&Q&_&U_3#%&e&X&s&a'#&e'7&o(o'_21,?&g&Y_3#%&m&^'#&e'+&i'?&s(w'c29,C_A#3_;#1&s&a')&h'1&l'E&v)%'f2?,F'7&o'?&s'S'%)3'm2M,M'G&w'['));'q2U,Q'q'3)O(#2k,[+/(k4I-K=e2-&W&R&a&V_3#%&g&Y&u&b'%&f'9
&p(q'`23,@&i&Z_3#%_;)9_A#3_;#1&u&b'+&i'3&m'G&w)''g2A,G'9&p'A&t'U'&)5'n2O,N'I&x'_'*)='r2W,R's'4)Q($2m,^+1(l4K-L=g2.&q&`_3#%&w&c'-&j'5&n'I&x))'h2C,H_A#3_;#1'%&f_9*_'A&t_7#w'Q'$'g'.)E'v2a,V(#'8)Y((2u,b+9
(p4S-P=o22`##m_g#['+&i_9%s'G&w'O'#'e'-)C'u2_,U'W''_5,a()';)a(+3#,e+?(s4Y-S=u25'U'&'_'*_5&5'g'._5#g(7'B)o(231,l+M(z4i-Z>+2<'o'2(+'<)c(,3%,f(?'F)w(639,p+U)&4q-`>32@(S'P*3(@3M,z+k)05--j>G2J-I)x6e.X@'3:IA
7t_34Q_E+7_G#;`_*7`w$k&S&P_C$=`G,=&Y&S_A4-&k&[_3#%_;/s_A#3_;#1_;+3';&q_747'K&y'a'+)?'s2Y,S'u'5)S(%2o,_+3(m4M-M=i2/&s&a_3#%&y&d'/&k'7&o'K&y)+'i2E,I_A#3_;#1''&g_91?'C&u_7#w'S'%'i'/)G'w2c,W(%'9)[()2w,c+;
(q4U-Q=q23`##m_g#['-&j_9%s'I&x_7-y'Y'(_53A_5-)+A(t4[-T=w26'W'''a'+_5&5'i'/_5#g(9'C)q(333,m+O)#4k-[>-2='q'3(-'=)e(-3',g(A'G)y(73;,q+W)'4s-a>52A(U'Q*5(A3O-#+m)15/-k>I2K-K)y6g.Y@)3;IC7ugW+K&U&Q_C)G`G(C&[
&T_A?=&m&^_3#%_;+y_A#3_;#1_;'9'=&r_7?G'M&z'c',)A't2[,T'w'6)U(&2q,`+5(n4O-N=k20&u&b_3#%'#&e'1&l'9&p'M&z)-'j2G,J_A#3_;#1')&h_9-E'E&v_7#w'U'&'k'0)I'x2e,X('':)_(*2y,d+=(r4W-R=s24`##m_g#['/&k_9%s'K&y_7*''[
')_5/G_5)/+C(u4_-U=y27'Y'('c',_5&5'k'0_5#g(;'D)s(435,n+Q)$4m-^>/2>'s'4(/'>)g(.3),h(C'H*#(83=,r+Y)(4u-b>72B(W'R*7(B3Q-$+o)251-l>K2L-M)z6i.Z@+3<IE7v&_&U_A1C&o&__3#%_;/S_A#3_;#1_;%c'?&s_71M_7>q'y'7)W('2s
,a+7(o4Q-O=m21&w&c_3#%_;?m_A#3_;#1_Y?m`##m_g#['1&l_9%s'M&z_7(O_7AS_5'W+E(v4a-V>#28'[')'e'-_5&5'm'1_5#g(='E)u(537,o+S)%4o-_>12?'u'5(1'?)i(/3+,i(E'I*%(93?,s+[))4w-c>92C(Y'S*9(C3S-%+q)353-m>M2M-O*#6k.[@-
3=IG7w''&g_3#%_;0/_A#3_;#1'3&m_9D''O'#_7%9_70C_5$A+G(w4c-W>%29`##m_g#['9&p_9'5_ME='e'-_7&e_C&W(%'9_52g(M'M*-(=3G,w+e)-5'-g>A2G(c'W*A(G3[-)+y)75;-q>U2Q-W*'6s.a@53AIO8#aw%ia)$w'?&s_9,g_M,Q'k'0_71_(#'8_5
$U(K'L*+(<3E,v+c),5%-f>?2F(+'<_5KY_;KS(i'Z*G(J3c-,,'):5A-t>[2T-_**6y.d@;3DIU8&'y'7()';_5$#(1'?_5%'_;-?(9'C_5%'_;$y(w'c*U(Q3q-3,5)A5O.#>k2[-m*17/.k@I3KIe8-(A'G_59c(k'[*I(K3e--,));5C-u>_2U)''g*_(U3y-7,=
)E5W.'>s2a-u*577.o@Q3OIm81);'q*s(a45-A,Q)O5m.1?/2k.1*?7K.y@g3YJ)8;/i+/9+/iBE4IKa9+U#=ezzZAzZZA]]
local Engine = {}
local _engineInitOk, _engineInitError = pcall(function()
do
local N, S = 15, 25
local BLACK, WHITE, WALL = 1, 2, 3
local DELTA = {S, 1, S + 1, S - 1}
local OFF = {-5, -4, -3, -2, -1, 1, 2, 3, 4, 5}
local POW = {}
for i = 1, 10 do POW[i] = math.floor(4 ^ (i - 1)) end
local function index(x, y) return (x + 4) * S + (y + 4) + 1 end
local CELLS, XY = {}, {}
for x = 1, N do
for y = 1, N do
local p = index(x, y)
CELLS[#CELLS + 1] = p
XY[p] = {x, y}
end
end
local NB = {{}, {}, {}, {}}
do
local valid = {}
for _, p in ipairs(CELLS) do valid[p] = true end
for d = 1, 4 do
for _, p in ipairs(CELLS) do
local t = {}
for i = 1, 10 do
local q = p - OFF[i] * DELTA[d]
if valid[q] then
t[#t + 1] = q
t[#t + 1] = POW[i]
end
end
NB[d][p] = t
end
end
end
local NONE, BLOCK2, OPEN2, BLOCK3, OPEN3, FOUR, DOUBLE4, OPEN4, FIVE, OVER = 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
local K_NONE, K_THREE, K_FOUR, K_33, K_43, K_OPEN4, K_FIVE = 0, 1, 2, 3, 4, 5, 6
local P_DEAD, P_OL, P_B1, P_F1, P_B2, P_F2, P_F2A, P_F2B, P_B3, P_F3, P_F3S, P_B4, P_F4, P_F5 = 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13
local SHAPE = {[0] = NONE, OVER, NONE, NONE, BLOCK2, OPEN2, OPEN2, OPEN2, BLOCK3, OPEN3, OPEN3, FOUR, OPEN4, FIVE}
local memo = {{}, {}}
local function classify(line, color)
local code = 0
for i = 1, 11 do code = code * 3 + line[i] end
local cached = memo[color][code]
if cached then return cached end
local real, full, first, last = 1, 1, 6, 6
local inc = 1
for i = 5, 1, -1 do
if line[i] == 1 then real = real + inc
elseif line[i] == 2 then break
else inc = 0 end
full = full + 1
first = i
end
inc = 1
for i = 7, 11 do
if line[i] == 1 then real = real + inc
elseif line[i] == 2 then break
else inc = 0 end
full = full + 1
last = i
end
local result
if color == BLACK and real >= 6 then result = P_OL
elseif real >= 5 then result = P_F5
elseif full < 5 then result = P_DEAD
else
local n = {[0] = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}
local five1, five2 = 0, 0
for i = first, last do
if line[i] == 0 then
local shifted = {}
for j = 1, 11 do
local k = j + i - 6
shifted[j] = (k >= 1 and k <= 11) and line[k] or 2
end
shifted[6] = 1
local p = classify(shifted, color)
if p == P_F5 then
if n[P_F5] == 0 then five1 = i elseif n[P_F5] == 1 then five2 = i end
end
n[p] = n[p] + 1
end
end
local threes = n[P_F3S] + n[P_F3]
if n[P_F5] >= 2 then
result = P_F4
if color == BLACK and five2 - five1 < 5 then result = P_OL end
elseif n[P_F5] == 1 then result = P_B4
elseif n[P_F4] >= 2 then result = P_F3S
elseif n[P_F4] == 1 then result = P_F3
elseif n[P_B4] > 0 then result = P_B3
elseif threes >= 4 then result = P_F2B
elseif threes >= 3 then result = P_F2A
elseif threes >= 1 then result = P_F2
elseif n[P_B3] > 0 then result = P_B2
elseif n[P_F2] + n[P_F2A] + n[P_F2B] > 0 then result = P_F1
elseif n[P_B2] > 0 then result = P_B1
else result = P_DEAD end
end
memo[color][code] = result
return result
end
local patTable = {{}, {}}
local function patOf(key, color)
local s = patTable[color][key]
if s then return s end
local line, k = {}, key
for i = 1, 10 do
local v = k % 4
k = (k - v) / 4
local pos = i <= 5 and i or i + 1
if v == 0 then line[pos] = 0
elseif v == color then line[pos] = 1
else line[pos] = 2 end
end
line[6] = 1
s = classify(line, color)
patTable[color][key] = s
return s
end
local function shapeOf(key, color)
return SHAPE[patOf(key, color)]
end
local EVALS, THREATS, SCORE_SELF, SCORE_OPPO = {{}, {}}, {{}, {}}, {{}, {}}, {{}, {}}
do
local alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
local digit = {}
for i = 1, 64 do digit[string.byte(alphabet, i)] = i - 1 end
local alphabet = {}
do
local n = 0
for code = 35, 122 do
if code ~= 92 and code ~= 93 then alphabet[code] = n n = n + 1 end
end
end
local values = {}
do
local text = string.gsub(RAPFI_PACKED, "%s", "")
local i = 1
local function read()
local a, b = string.byte(text, i, i + 1)
i = i + 2
return alphabet[a] * 86 + alphabet[b]
end
while i <= #text do
local v = read()
if v < 5000 then
values[#values + 1] = v - 300
else
local from = #values - read()
for k = 1, v - 5000 do values[#values + 1] = values[from + k] end
end
end
end
local cursor = 0
local function take(count)
local out = {}
for k = 1, count do out[k] = values[cursor + k] end
cursor = cursor + count
return out
end
EVALS[1], EVALS[2] = take(2380), take(2380)
THREATS[1], THREATS[2] = take(2048), take(2048)
for c, raw in ipairs({take(4760), take(4760)}) do
for i = 1, #raw / 2 do
SCORE_SELF[c][i], SCORE_OPPO[c][i] = raw[i * 2 - 1], raw[i * 2]
end
end
end
local PCODE = {}
do
local count = 0
for a = 0, 13 do
for b = a, 13 do
for c = b, 13 do
for d = c, 13 do
count = count + 1
PCODE[a * 2744 + b * 196 + c * 14 + d] = count
end
end
end
end
end
local function pcodeOf(a, b, c, d)
if a > b then a, b = b, a end
if c > d then c, d = d, c end
if a > c then a, c = c, a end
if b > d then b, d = d, b end
if b > c then b, c = c, b end
return PCODE[a * 2744 + b * 196 + c * 14 + d]
end
local P4_NONE, P4_FORBID, L_FLEX2, K_BLOCK3, J_FLEX2_2X, I_BLOCK3_PLUS, H_FLEX3, G_FLEX3_PLUS, F_FLEX3_2X, E_BLOCK4, D_BLOCK4_PLUS, C_BLOCK4_FLEX3, B_FLEX4, A_FIVE = 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13
local function pattern4Of(a, b, c, d, forbid)
local n = {[0] = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}
n[a] = n[a] + 1; n[b] = n[b] + 1; n[c] = n[c] + 1; n[d] = n[d] + 1
if n[P_F5] >= 1 then return A_FIVE end
local f3, f2 = n[P_F3] + n[P_F3S], n[P_F2] + n[P_F2A] + n[P_F2B]
if forbid and (n[P_OL] >= 1 or n[P_F4] + n[P_B4] >= 2 or f3 >= 2) then return P4_FORBID end
if n[P_B4] >= 2 or n[P_F4] >= 1 then return B_FLEX4 end
if n[P_B4] >= 1 then
if f3 >= 1 then return C_BLOCK4_FLEX3 end
if n[P_B3] >= 1 or f2 >= 1 then return D_BLOCK4_PLUS end
return E_BLOCK4
end
if f3 >= 1 then
if f3 >= 2 then return F_FLEX3_2X end
if n[P_B3] >= 1 or f2 >= 1 then return G_FLEX3_PLUS end
return H_FLEX3
end
if n[P_B3] >= 2 or (n[P_B3] >= 1 and f2 >= 1) then return I_BLOCK3_PLUS end
if f2 >= 2 then return J_FLEX2_2X end
if n[P_B3] >= 1 then return K_BLOCK3 end
if f2 >= 1 then return L_FLEX2 end
return P4_NONE
end
local COMBO = {{}, {}}
local function makeCombo(c, code)
local p = {}
local rest = code
for i = 1, 4 do
p[i] = rest % 14
rest = (rest - p[i]) / 14
end
local five, over, open4, fours, threes = false, false, false, 0, 0
for i = 1, 4 do
local s = SHAPE[p[i]]
if s == FIVE then five = true
elseif s == OVER then over = true
elseif s == OPEN4 then open4 = true; fours = fours + 1
elseif s == FOUR then fours = fours + 1
elseif s == OPEN3 then threes = threes + 1 end
end
local k
local forbidden = c == BLACK and not five and (over or fours >= 2)
if five then k = K_FIVE
elseif forbidden then k = -1
elseif open4 or fours >= 2 then k = K_OPEN4
elseif fours == 1 and threes >= 1 then k = K_43
elseif c == WHITE and threes >= 2 then k = K_33
elseif fours == 1 then k = K_FOUR
elseif threes >= 1 then k = K_THREE
else k = K_NONE end
local code2 = pcodeOf(p[1], p[2], p[3], p[4])
local r = {
k, fours > 0 and k >= 0,
c == BLACK and not five and not forbidden and threes >= 2,
pattern4Of(p[1], p[2], p[3], p[4], c == BLACK),
SCORE_SELF[c][code2], SCORE_OPPO[c][code2], EVALS[c][code2],
}
COMBO[c][code] = r
return r
end
local Z1, Z2 = {{}, {}}, {{}, {}}
for c = 1, 2 do
for _, p in ipairs(CELLS) do
Z1[c][p] = math.random(1, 2147483646)
Z2[c][p] = math.random(1, 2147483646)
end
end
local SIDE1 = math.random(1, 2147483646)
local bxor = bit32.bxor
local WIN = 10000000
local W1, W2, W3 = 14, 12, 8 -- 탐색 폭(깊은 곳 / 중간 / 얕은 곳)
local WIN_LIMIT = WIN - 1000
local ATTACK_MARGIN, DEFENSE_MARGIN = 40, 55 -- 성향 모드가 양보할 수 있는 평가치
local ABORT = "gomoku_abort"
function Engine.new(isCancelled)
local widthDeep, widthMid, widthShallow = 14, 12, 8
local board, near = {}, {}
local key = {{}, {}, {}, {}}
local shape = {{{}, {}, {}, {}}, {{}, {}, {}, {}}}
local pat = {{{}, {}, {}, {}}, {{}, {}, {}, {}}}
local kind = {{}, {}}
local scoreSelf, scoreOppo = {{}, {}}, {{}, {}}
local p4 = {{}, {}}
local cnt4 = {{[0] = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}, {[0] = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}}
local before = {} -- 각 착수 직전의 평가값
local dbl3 = {}
local evalv = {{}, {}}
local sum = {0, 0}
local cnt = {{[0] = 0, 0, 0, 0, 0, 0, 0}, {[0] = 0, 0, 0, 0, 0, 0, 0}}
local fourCells = {0, 0}
local hasFour = {{}, {}}
local stack, top = {}, 0
local h1, h2 = 0, 0
local stones = 0
for p = 1, S * S do board[p] = WALL end
for _, p in ipairs(CELLS) do board[p] = 0; near[p] = 0 end
for d = 1, 4 do
for _, p in ipairs(CELLS) do
local k = 0
for i = 1, 10 do
if board[p + OFF[i] * DELTA[d]] == WALL then k = k + WALL * POW[i] end
end
key[d][p] = k
end
end
local function detach(p)
for c = 1, 2 do
local k = kind[c][p]
if k then
if k >= 0 then cnt[c][k] = cnt[c][k] - 1 end
sum[c] = sum[c] - evalv[c][p]
cnt4[c][p4[c][p]] = cnt4[c][p4[c][p]] - 1
if hasFour[c][p] then fourCells[c] = fourCells[c] - 1 end
kind[c][p] = nil
end
end
end
local function combine(p, c)
local pt = pat[c]
local code = pt[1][p] + pt[2][p] * 14 + pt[3][p] * 196 + pt[4][p] * 2744
local r = COMBO[c][code] or makeCombo(c, code)
local k, four, level = r[1], r[2], r[4]
if c == BLACK then dbl3[p] = r[3] end
kind[c][p] = k
hasFour[c][p] = four
p4[c][p] = level
scoreSelf[c][p], scoreOppo[c][p] = r[5], r[6]
evalv[c][p] = r[7]
if k >= 0 then cnt[c][k] = cnt[c][k] + 1 end
cnt4[c][level] = cnt4[c][level] + 1
sum[c] = sum[c] + r[7]
if four then fourCells[c] = fourCells[c] + 1 end
end
local function setLine(p, d, a, b)
pat[1][d][p], pat[2][d][p] = a, b
shape[1][d][p], shape[2][d][p] = SHAPE[a], SHAPE[b]
end
local function refresh(p)
detach(p)
for d = 1, 4 do
setLine(p, d, patOf(key[d][p], 1), patOf(key[d][p], 2))
end
combine(p, 1)
combine(p, 2)
end
for _, p in ipairs(CELLS) do refresh(p) end
local function addKeys(p, v)
for d = 1, 4 do
local kd, nb = key[d], NB[d][p]
for i = 1, #nb, 2 do
local q = nb[i]
kd[q] = kd[q] + v * nb[i + 1]
end
end
end
local function updateAround(p, v)
local t1, t2 = patTable[1], patTable[2]
for d = 1, 4 do
local kd, nb = key[d], NB[d][p]
local s1, s2 = pat[1][d], pat[2][d]
for i = 1, #nb, 2 do
local q = nb[i]
local k = kd[q] + v * nb[i + 1]
kd[q] = k
if board[q] == 0 then
local a = t1[k] or patOf(k, 1)
local b = t2[k] or patOf(k, 2)
if a ~= s1[q] or b ~= s2[q] then
detach(q)
setLine(q, d, a, b)
combine(q, 1)
combine(q, 2)
end
end
end
end
end
local function addNear(p, v)
for dx = -2, 2 do
for dy = -2, 2 do
local q = p + dx * S + dy
if near[q] then near[q] = near[q] + v end
end
end
end
local function place(p, c)
before[top + 1] = sum[1] - sum[2]
detach(p)
board[p] = c
addNear(p, 1)
h1, h2 = bxor(h1, Z1[c][p]), bxor(h2, Z2[c][p])
top = top + 1
stack[top] = p
stones = stones + 1
updateAround(p, c)
end
local function remove()
local p = stack[top]
top = top - 1
stones = stones - 1
local c = board[p]
board[p] = 0
addNear(p, -1)
h1, h2 = bxor(h1, Z1[c][p]), bxor(h2, Z2[c][p])
updateAround(p, -c)
refresh(p)
end
local function isForbidden(p)
local fours, threes, over = 0, {}, false
for d = 1, 4 do
local s = shapeOf(key[d][p], BLACK)
if s == FIVE then return false
elseif s == OVER then over = true
elseif s == FOUR or s == OPEN4 then fours = fours + 1
elseif s == DOUBLE4 then fours = fours + 2
elseif s == OPEN3 then threes[#threes + 1] = d end
end
if over or fours >= 2 then return true end
if #threes < 2 then return false end
board[p] = BLACK
addKeys(p, BLACK)
local real = 0
for _, d in ipairs(threes) do
local found = false
for off = -4, 4 do
local q = p + off * DELTA[d]
if off ~= 0 and board[q] == 0 and shapeOf(key[d][q], BLACK) == OPEN4 and not isForbidden(q) then
found = true
break
end
if found then break end
end
if found then real = real + 1 end
end
board[p] = 0
addKeys(p, -BLACK)
return real >= 2
end
local function legal(p, c)
if c == WHITE then return true end
if kind[1][p] == -1 then return false end
if dbl3[p] and isForbidden(p) then return false end
return true
end
local ticks, deadline, slice = 0, math.huge, os.clock()
local cancelled = false
local function tick()
ticks = ticks + 1
if ticks % 16 ~= 0 then return end
local now = os.clock()
if now > deadline then error(ABORT, 0) end
if now - slice > 0.05 then -- Roblox에서 계산 시간 확보 (생각 중 화면이 약간 끊길 수 있음)
task.wait()
slice = os.clock()
if isCancelled and isCancelled() then
cancelled = true
error(ABORT, 0)
end
end
end
local function findKind(c, k)
if cnt[c][k] == 0 then return nil end
for _, p in ipairs(CELLS) do
if board[p] == 0 and kind[c][p] == k and legal(p, c) then return p end
end
return nil
end
local function fives(c)
local first, n = nil, 0
if cnt[c][K_FIVE] == 0 then return nil, 0 end
for _, p in ipairs(CELLS) do
if board[p] == 0 and kind[c][p] == K_FIVE then
first = first or p
n = n + 1
if n >= 2 then break end
end
end
return first, n
end
local vcfFail = {}
local function vcf(me, depth)
tick()
local opp = 3 - me
local win = fives(me)
if win then return win, 1 end
if fourCells[me] == 0 or depth <= 0 then return nil end
local block, n = fives(opp)
if n >= 2 then return nil end
local hk = h1 * 2 + me
local f = vcfFail[hk]
if f and f.h2 == h2 and f.depth >= depth then return nil end
local moves = {}
if block then
if hasFour[me][block] and legal(block, me) then moves[1] = block end
else
for _, p in ipairs(CELLS) do
if board[p] == 0 and hasFour[me][p] and legal(p, me) then moves[#moves + 1] = p end
end
table.sort(moves, function(a, b) return scoreSelf[me][a] + scoreOppo[opp][a] > scoreSelf[me][b] + scoreOppo[opp][b] end)
end
for _, m in ipairs(moves) do
place(m, me)
local len
if cnt[opp][K_FIVE] == 0 then
local r, c = fives(me)
if c >= 2 then
len = 3
elseif c == 1 then
if not legal(r, opp) then
len = 3
else
place(r, opp)
local _, sub = vcf(me, depth - 1)
if sub then len = sub + 2 end
remove()
end
end
end
remove()
if len then return m, len end
end
vcfFail[hk] = {h2 = h2, depth = depth}
return nil
end
local function defenses(me, opp)
local set, list = {}, {}
local function add(q)
if board[q] == 0 and not set[q] and legal(q, opp) then
set[q] = true
list[#list + 1] = q
end
end
local threat = false
for _, t in ipairs(CELLS) do
if board[t] == 0 then
local k = kind[me][t]
local real = (k == K_OPEN4 or k == K_43) and legal(t, me)
if real and k == K_43 then
place(t, me)
real = findKind(me, K_OPEN4) ~= nil
remove()
if real then
for d = 1, 4 do
if shape[me][d][t] == FOUR then
for off = -4, 4 do
local b = t + off * DELTA[d]
if off ~= 0 and board[b] == 0 and shape[me][d][b] >= FOUR then
if hasFour[opp][b] then real = false end
for e = 1, 4 do
if shape[opp][e][b] >= BLOCK2 then
for o = -4, 4 do add(b + o * DELTA[e]) end
end
end
end
end
end
end
end
end
if real then
threat = true
for d = 1, 4 do
if shape[me][d][t] >= OPEN3 then
for off = -4, 4 do
local q = t + off * DELTA[d]
if board[q] == 0 then add(q) end
end
end
end
end
end
end
if not threat then return nil end
for _, q in ipairs(CELLS) do
if board[q] == 0 and (hasFour[me][q] or hasFour[opp][q]) then add(q) end
end
return list
end
local vctFail = {}
local function vct(me, depth, limit)
limit = limit or math.huge
tick()
local opp = 3 - me
local win = fives(me)
if win then return win, 1 end
local block, n = fives(opp)
if n >= 2 then return nil end
if not block then
local o4 = findKind(me, K_OPEN4)
if o4 and limit >= 3 then return o4, 3 end
end
local m4, l4 = vcf(me, math.min(14, math.floor((limit - 1) / 2)))
if m4 then return m4, l4 end
if depth <= 0 or limit < 5 then return nil end
local hk = h1 * 2 + me
local f = vctFail[hk]
if f and f.h2 == h2 and f.depth >= depth and f.limit >= limit then return nil end
local oppThree = findKind(opp, K_OPEN4) ~= nil
local moves = {}
if block then
if kind[me][block] >= K_THREE and legal(block, me) then moves[1] = block end
else
for _, p in ipairs(CELLS) do
if board[p] == 0 and kind[me][p] >= K_THREE and (not oppThree or hasFour[me][p]) and legal(p, me) then
moves[#moves + 1] = p
end
end
table.sort(moves, function(a, b)
return scoreSelf[me][a] + scoreOppo[opp][a] > scoreSelf[me][b] + scoreOppo[opp][b]
end)
end
for i = 1, math.min(#moves, 12) do
local m = moves[i]
place(m, me)
local longest
if cnt[opp][K_FIVE] == 0 then
local r, c = fives(me)
local replies
if c >= 2 then
longest = 3
else
if c == 1 then
replies = legal(r, opp) and {r} or {}
else
replies = defenses(me, opp)
end
if replies then
longest = 3
for _, q in ipairs(replies) do
place(q, opp)
local _, sub = vct(me, depth - 1, limit - 2)
remove()
if not sub then longest = nil; break end
if sub + 2 > longest then longest = sub + 2 end
end
end
end
end
remove()
if longest then return m, longest end
end
vctFail[hk] = {h2 = h2, depth = depth, limit = limit}
return nil
end
local function threatMask(me)
local a, b = cnt4[me], cnt4[3 - me]
local m = 0
if b[A_FIVE] > 0 then m = m + 1 end
if a[B_FLEX4] > 0 then m = m + 2 end
if b[B_FLEX4] > 0 then m = m + 4 end
if a[D_BLOCK4_PLUS] + a[C_BLOCK4_FLEX3] > 0 then m = m + 8 end
if a[E_BLOCK4] > 0 then m = m + 16 end
if a[G_FLEX3_PLUS] + a[F_FLEX3_2X] > 0 then m = m + 32 end
if a[H_FLEX3] > 0 then m = m + 64 end
if b[D_BLOCK4_PLUS] + b[C_BLOCK4_FLEX3] > 0 then m = m + 128 end
if b[E_BLOCK4] > 0 then m = m + 256 end
if b[G_FLEX3_PLUS] + b[F_FLEX3_2X] > 0 then m = m + 512 end
if b[H_FLEX3] > 0 then m = m + 1024 end
return m
end
local function evaluate(me)
local v = sum[1] - sum[2]
if top > 0 then v = (v + before[top]) / 2 end
if me == WHITE then v = -v end
return v + THREATS[me][threatMask(me) + 1]
end
local function ordered(me, limit, ttMove, killer, history)
local opp = 3 - me
local list, value = {}, {}
local mustDefend = cnt[opp][K_OPEN4] > 0 and findKind(opp, K_OPEN4) ~= nil
for _, p in ipairs(CELLS) do
if board[p] == 0 and near[p] > 0
and (not mustDefend or kind[opp][p] >= K_FOUR or kind[opp][p] == -1 or hasFour[me][p])
and legal(p, me) then
local v = scoreSelf[me][p] + scoreOppo[opp][p]
if p == ttMove then v = v + 1e9
elseif killer and (p == killer[1] or p == killer[2]) then v = v + 20 end
if history then v = v + math.min(history[p] or 0, 16) end
list[#list + 1] = p
value[p] = v
end
end
table.sort(list, function(a, b) return value[a] > value[b] end)
if not mustDefend then
for i = #list, limit + 1, -1 do list[i] = nil end
end
return list
end
local tt, killers, history = {}, {}, {}
local nodes = 0
local rootDepth = 1
local function search(me, depth, alpha, beta, ply)
tick()
nodes = nodes + 1
local opp = 3 - me
if cnt[me][K_FIVE] > 0 then return WIN - ply - 1 end
local block, n = fives(opp)
if block then
if n >= 2 or not legal(block, me) then return -(WIN - ply - 2) end
if ply >= 40 then return evaluate(me) end
place(block, me)
local v = -search(opp, depth, -beta, -alpha, ply + 1)
remove()
return v
end
if cnt[me][K_OPEN4] > 0 and findKind(me, K_OPEN4) then return WIN - ply - 3 end
if stones >= N * N then return 0 end
if depth <= 0 and ply <= rootDepth + 3 and cnt[opp][K_OPEN4] > 0 and findKind(opp, K_OPEN4) then
depth = 1
end
if depth <= 0 then
if fourCells[me] > 0 and cnt[me][K_43] > 0 then
local m, len = vcf(me, 6)
if m then return WIN - ply - len end
end
return evaluate(me)
end
local hk = me == BLACK and h1 or bxor(h1, SIDE1)
local e = tt[hk]
local ttMove
if e and e.h2 == h2 then
ttMove = e.move
if e.depth >= depth then
local v = e.value
if v > WIN_LIMIT then v = v - ply elseif v < -WIN_LIMIT then v = v + ply end
if e.flag == 0 then return v
elseif e.flag == 1 and v >= beta then return v
elseif e.flag == 2 and v <= alpha then return v end
end
end
local width = depth >= 5 and widthDeep or depth >= 3 and widthMid or widthShallow
local moves = ordered(me, width, ttMove, killers[ply], history)
if #moves == 0 then return evaluate(me) end
local best, bestMove, startAlpha = -math.huge, nil, alpha
for i, m in ipairs(moves) do
local quiet = kind[me][m] == K_NONE and kind[opp][m] == K_NONE
place(m, me)
local v
if i == 1 then
v = -search(opp, depth - 1, -beta, -alpha, ply + 1)
else
local reduce = (depth >= 3 and i > 5 and quiet) and 1 or 0
v = -search(opp, depth - 1 - reduce, -alpha - 1, -alpha, ply + 1)
if v > alpha and (reduce > 0 or v < beta) then
v = -search(opp, depth - 1, -beta, -alpha, ply + 1)
end
end
remove()
if v > best then best, bestMove = v, m end
if v > alpha then alpha = v end
if alpha >= beta then
local k = killers[ply]
if not k then k = {}; killers[ply] = k end
if k[1] ~= m then k[2], k[1] = k[1], m end
history[m] = (history[m] or 0) + depth * depth
break
end
end
local store = best
if store > WIN_LIMIT then store = store + ply elseif store < -WIN_LIMIT then store = store - ply end
tt[hk] = {h2 = h2, depth = depth, value = store, move = bestMove,
flag = (best <= startAlpha and 2) or (best >= beta and 1) or 0}
return best
end
local function limited(seconds, fn, ...)
local mark, old = top, deadline
deadline = math.min(old, os.clock() + seconds)
local ok, a, b = pcall(fn, ...)
deadline = old
if not ok then
while top > mark do remove() end
if a ~= ABORT or cancelled then error(a, 0) end
return false
end
return true, a, b
end
local function shortest(me, move, len, seconds)
local finish = os.clock() + seconds
for limit = 3, len - 2, 2 do
local left = finish - os.clock()
if left <= 0 then break end
local ok, m, l = limited(left, vct, me, math.min(16, (limit - 3) / 2), limit)
if not ok then break end
if m then return m, l end
end
return move, len
end
local state = {}
function state.load(history_)
for _, h in ipairs(history_) do place(index(h.x, h.y), h.color) end
end
function state.forbidden(x, y)
local p = index(x, y)
return board[p] == 0 and near[p] > 0 and not legal(p, BLACK)
end
local info = {depth = 0}
local function progress()
if state.onProgress then state.onProgress(info) end
end
local function coord(p) return {x = XY[p][1], y = XY[p][2]} end
local function principal(me, first)
if not first or board[first] ~= 0 then return "" end
local names, mark, color, p = {}, top, me, first
while p and board[p] == 0 and legal(p, color) and #names < 5 do
names[#names + 1] = string.sub("ABCDEFGHIJKLMNO", XY[p][1], XY[p][1]) .. (16 - XY[p][2])
place(p, color)
color = 3 - color
local e = tt[color == BLACK and h1 or bxor(h1, SIDE1)]
p = (e and e.h2 == h2) and e.move or nil
end
while top > mark do remove() end
return table.concat(names, " ")
end
local function think(me, budget, maxDepth, profile, bookCandidates)
info = {depth = 0}
state.info = info
widthDeep, widthMid, widthShallow = 20, 16, 10
local opp = 3 - me
local function out(p, len)
if not p then return nil end
info.best = coord(p)
if len then info.mate = len end
return XY[p][1], XY[p][2], len
end
if stones == 0 then
info.score, info.best = 0, {x = 8, y = 8}
return 8, 8, nil
end
info.score = evaluate(me)
local win = fives(me)
if win then return out(win, 1) end
local block, blockCount = fives(opp)
local forced = block and blockCount == 1 and legal(block, me)
if forced then
info.best = coord(block)
progress()
budget = math.min(budget * 0.4, 4)
deadline = os.clock() + budget
place(block, me)
local proved, reply, replyLen = limited(budget * 0.25, vcf, opp, 30)
remove()
if proved and reply then info.mate = -(replyLen + 1) end
elseif block and (blockCount >= 2 or not legal(block, me)) then
info.mate = -2
end
local rootLimit = 32
local candidates = ordered(me, rootLimit)
if bookCandidates and #bookCandidates > 0 then
local prefix, seen = {}, {}
for _, move in ipairs(bookCandidates) do
if move.x and move.y and move.x >= 1 and move.x <= N and move.y >= 1 and move.y <= N then
local p = index(move.x, move.y)
if board[p] == 0 and legal(p, me) and not seen[p] then
seen[p] = true
prefix[#prefix + 1] = p
end
end
end
if #prefix > 0 then
for _, p in ipairs(candidates) do
if not seen[p] then
seen[p] = true
prefix[#prefix + 1] = p
end
end
candidates = prefix
end
end
if forced then candidates = {block} end
if #candidates == 0 then
for _, p in ipairs(CELLS) do
if board[p] == 0 and legal(p, me) then return out(p) end
end
return nil
end
local open4 = not block and findKind(me, K_OPEN4)
if open4 then return out(open4, 3) end
local start = os.clock()
deadline = start + budget
local attack, defense = profile == "attack", profile == "defense"
local bonus = {}
if attack or defense then
local gain = {}
for _, p in ipairs(candidates) do
local mine, theirs = sum[me] - evalv[me][p], sum[opp]
place(p, me)
local d = attack and (sum[me] - mine) or (theirs - sum[opp])
remove()
gain[p] = d
end
local order = {}
for p in pairs(gain) do order[#order + 1] = p end
table.sort(order, function(a, b)
if gain[a] ~= gain[b] then return gain[a] < gain[b] end
return a < b
end)
for i, p in ipairs(order) do
local rank = (i - 1) / math.max(1, #order - 1)
if attack then rank = (kind[me][p] >= K_THREE and 0.6 or 0) + rank * 0.4 end
bonus[p] = (attack and ATTACK_MARGIN or DEFENSE_MARGIN) * rank
end
end
local ok, m, len
if not forced then ok, m, len = limited(budget * 0.15, vcf, me, 30) end
if ok and m then return out(shortest(me, m, len, budget * 0.25)) end
for depth = 2, (forced and 0 or attack and 12 or 10), 2 do
local left = start + budget * (attack and 0.5 or 0.4) - os.clock()
if left <= 0 then break end
ok, m, len = limited(left, vct, me, depth)
if not ok then break end
if m then return out(shortest(me, m, len, budget * 0.25)) end
end
local banned = {}
local bestMove, bestValue = candidates[1], -math.huge
local function rootSearch(depth, moves)
local alpha, best, bestM, bestRaw = -math.huge, -math.huge, nil, nil
rootDepth = depth
for i, mv in ipairs(moves) do
local extra = bonus[mv] or 0
local target = alpha - extra
place(mv, me)
local v
if i == 1 then
v = -search(opp, depth - 1, -math.huge, -target, 1)
else
v = -search(opp, depth - 1, -target - 1, -target, 1)
if v > target then
v = -search(opp, depth - 1, -math.huge, -target, 1)
end
end
remove()
local score = math.abs(v) > WIN_LIMIT and v or v + extra
if score > best then best, bestM, bestRaw = score, mv, v end
if score > alpha then alpha = score end
end
return bestM, bestRaw
end
local function iterate(limitTime)
local moves = {}
for _, mv in ipairs(candidates) do
if not banned[mv] then moves[#moves + 1] = mv end
end
if #moves == 0 then return false end
if not bestMove or banned[bestMove] then bestMove = moves[1] end
for depth = 1, maxDepth do
local left = limitTime - os.clock()
if left <= 0 then break end
local done, iterationMove, iterationValue = limited(left, rootSearch, depth, moves)
if not done then break end
if iterationMove then
bestMove, bestValue = iterationMove, iterationValue
for i, mv in ipairs(moves) do
if mv == bestMove then
table.remove(moves, i)
table.insert(moves, 1, bestMove)
break
end
end
info.score, info.depth, info.best = bestValue, depth, coord(bestMove)
progress()
end
if math.abs(bestValue) > WIN_LIMIT or (#moves == 1 and not forced) then break end
end
return true
end
iterate(start + budget * (defense and 0.65 or 0.75))
local verifyEnd = start + budget
deadline = verifyEnd
local attempts = 0
while bestMove and os.clock() < verifyEnd and attempts < (defense and 6 or 4) do
local choice = bestMove
if board[choice] ~= 0 then break end
place(choice, me)
local refuted = false
for depth = 0, (defense and 10 or 8), 2 do
local left = math.min(budget * 0.12, verifyEnd - os.clock())
if left <= 0 then break end
local done, reply = limited(left, vct, opp, depth)
if not done then break end
if reply then refuted = true; break end
end
remove()
if not refuted then break end
banned[choice] = true
attempts = attempts + 1
if not iterate(math.min(verifyEnd, os.clock() + budget * 0.12)) then break end
end
if bestMove and banned[bestMove] then
info.danger, info.score = true, math.min(info.score or 0, -1500)
end
info.line = principal(me, bestMove)
return out(bestMove)
end
function state.threats()
local key = {[K_FIVE] = "five", [K_OPEN4] = "open4", [K_43] = "f43", [K_33] = "d33", [K_FOUR] = "four", [K_THREE] = "three"}
local result = {}
for c = 1, 2 do
local t = {five = 0, open4 = 0, f43 = 0, d33 = 0, four = 0, three = 0}
for _, p in ipairs(CELLS) do
local k = board[p] == 0 and key[kind[c][p]]
if k and legal(p, c) then t[k] = t[k] + 1 end
end
result[c] = t
end
return result
end
function state.think(me, budget, maxDepth, profile, bookCandidates)
local ok, x, y, len = pcall(think, me, budget, maxDepth, profile, bookCandidates)
if ok then return x, y, len end
if x ~= ABORT then error(x, 0) end
return nil
end
return state
end
end
end)
if not _engineInitOk then
warn("[오목 AI] 엔진 초기화 오류: " .. tostring(_engineInitError))
Engine.new = function()
local fallback = {occupied = {}}
function fallback.load(moves)
for _, move in ipairs(moves) do
fallback.occupied[move.x .. ":" .. move.y] = true
end
end
function fallback.forbidden(x, y) return false end
function fallback.think() return nil end
return fallback
end
end
local oldGui = playerGui:FindFirstChild("GomokuGui")
if oldGui then oldGui:Destroy() end
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "GomokuGui"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 9999
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Enabled = true
screenGui.Parent = playerGui
local mainFrame = Instance.new("Frame", screenGui)
mainFrame.Size, mainFrame.Position = EXPANDED_SIZE, UDim2.new(0.5, -142, 0.5, -137)
mainFrame.BackgroundColor3, mainFrame.BorderSizePixel, mainFrame.Active, mainFrame.ClipsDescendants = Color3.fromRGB(35, 35, 40), 0, true, true
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 8)
local topBar = Instance.new("Frame", mainFrame)
topBar.Size, topBar.BackgroundColor3, topBar.BorderSizePixel, topBar.Active, topBar.ZIndex = UDim2.new(1, 0, 0, 30), Color3.fromRGB(48, 48, 55), 0, true, 5
Instance.new("UICorner", topBar).CornerRadius = UDim.new(0, 8)
local statusLabel = Instance.new("TextLabel", topBar)
statusLabel.Size, statusLabel.Position, statusLabel.BackgroundTransparency, statusLabel.ZIndex = UDim2.new(1, -198, 1, 0), UDim2.new(0, 8, 0, 0), 1, 6
statusLabel.TextColor3, statusLabel.Font, statusLabel.TextSize, statusLabel.TextXAlignment = Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 11, Enum.TextXAlignment.Left
local minButton = Instance.new("TextButton", topBar)
minButton.Size, minButton.Position, minButton.ZIndex = UDim2.new(0, 20, 0, 20), UDim2.new(1, -24, 0.5, -10), 6
minButton.BackgroundColor3, minButton.TextColor3, minButton.Font, minButton.TextSize, minButton.Text = Color3.fromRGB(80, 80, 90), Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 14, "-"
Instance.new("UICorner", minButton).CornerRadius = UDim.new(0, 5)
local resetButton = Instance.new("TextButton", topBar)
resetButton.Size, resetButton.Position, resetButton.ZIndex = UDim2.new(0, 38, 0, 20), UDim2.new(1, -65, 0.5, -10), 6
resetButton.BackgroundColor3, resetButton.TextColor3, resetButton.Font, resetButton.TextSize, resetButton.Text = Color3.fromRGB(210, 65, 65), Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 10, "초기화"
Instance.new("UICorner", resetButton).CornerRadius = UDim.new(0, 5)
local undoButton = Instance.new("TextButton", topBar)
undoButton.Size, undoButton.Position, undoButton.ZIndex = UDim2.new(0, 38, 0, 20), UDim2.new(1, -106, 0.5, -10), 6
undoButton.BackgroundColor3, undoButton.TextColor3, undoButton.Font, undoButton.TextSize, undoButton.Text = Color3.fromRGB(70, 130, 200), Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 10, "무르기"
Instance.new("UICorner", undoButton).CornerRadius = UDim.new(0, 5)
local modeButton = Instance.new("TextButton", topBar)
modeButton.Size, modeButton.Position, modeButton.ZIndex = UDim2.new(0, 46, 0, 20), UDim2.new(1, -155, 0.5, -10), 6
modeButton.BackgroundColor3, modeButton.TextColor3, modeButton.Font, modeButton.TextSize, modeButton.Text = MODES[modeIndex].color, Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 10, MODES[modeIndex].name
Instance.new("UICorner", modeButton).CornerRadius = UDim.new(0, 5)
local boardFrame = Instance.new("Frame", mainFrame)
boardFrame.Size, boardFrame.Position, boardFrame.ZIndex = UDim2.new(0, 225, 0, 225), UDim2.new(0, 30, 0, 40), 2
boardFrame.BackgroundColor3, boardFrame.BorderSizePixel, boardFrame.BorderColor3 = Color3.fromRGB(218, 165, 95), 1, Color3.fromRGB(100, 70, 30)
local gridLayout = Instance.new("UIGridLayout", boardFrame)
gridLayout.CellSize, gridLayout.CellPadding, gridLayout.SortOrder = UDim2.new(1 / BOARD_SIZE, 0, 1 / BOARD_SIZE, 0), UDim2.new(0, 0, 0, 0), Enum.SortOrder.LayoutOrder
local recordButton = Instance.new("TextButton", topBar)
recordButton.Size, recordButton.Position, recordButton.ZIndex = UDim2.new(0, 32, 0, 20), UDim2.new(1, -191, 0.5, -10), 6
recordButton.BackgroundColor3, recordButton.TextColor3, recordButton.Font, recordButton.TextSize, recordButton.Text = Color3.fromRGB(170, 120, 50), Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 10, "기보"
Instance.new("UICorner", recordButton).CornerRadius = UDim.new(0, 5)
local analysisSize -- 분석 패널이 만들어진 뒤 연결됨
local function applySize()
mainFrame.Size = isMinimized and UDim2.new(0, BASE_WIDTH, 0, 30) or UDim2.new(0, analysisSize.width(), 0, analysisSize.height())
end
local LETTERS = "ABCDEFGHIJKLMNO"
local function coordLabel(text, position, size)
local label = Instance.new("TextLabel", mainFrame)
label.Position, label.Size, label.BackgroundTransparency, label.ZIndex = position, size, 1, 3
label.Text, label.TextColor3, label.Font, label.TextSize = text, Color3.fromRGB(200, 200, 210), Enum.Font.GothamBold, 8
end
for i = 1, BOARD_SIZE do
coordLabel(string.sub(LETTERS, i, i), UDim2.new(0, 30 + (i - 1) * 15, 0, 265), UDim2.new(0, 15, 0, 10))
coordLabel(tostring(BOARD_SIZE + 1 - i), UDim2.new(0, 14, 0, 40 + (i - 1) * 15), UDim2.new(0, 15, 0, 15))
end
local recordOverlay = Instance.new("Frame", screenGui)
recordOverlay.Name = "RecordOverlay"
recordOverlay.Size = UDim2.fromScale(1, 1)
recordOverlay.Position = UDim2.fromScale(0, 0)
recordOverlay.BackgroundColor3 = Color3.fromRGB(8, 8, 12)
recordOverlay.BackgroundTransparency = 0.28
recordOverlay.BorderSizePixel = 0
recordOverlay.Active = true -- 기보 창이 열려 있을 때 뒤쪽 바둑판 입력을 막음
recordOverlay.Visible = false
recordOverlay.ZIndex = 50
local recordPanel = Instance.new("Frame", recordOverlay)
recordPanel.Name = "RecordPanel"
recordPanel.AnchorPoint = Vector2.new(0.5, 0.5)
recordPanel.Position = UDim2.fromScale(0.5, 0.5)
recordPanel.Size = UDim2.new(0.94, 0, 0.86, 0)
recordPanel.BackgroundColor3 = Color3.fromRGB(34, 34, 41)
recordPanel.BorderSizePixel = 0
recordPanel.ZIndex = 51
Instance.new("UICorner", recordPanel).CornerRadius = UDim.new(0, 12)
local recordConstraint = Instance.new("UISizeConstraint", recordPanel)
recordConstraint.MinSize = Vector2.new(270, 240)
recordConstraint.MaxSize = Vector2.new(940, 760)
local recordStroke = Instance.new("UIStroke", recordPanel)
recordStroke.Color = Color3.fromRGB(95, 95, 108)
recordStroke.Thickness = 1.5
local recordHeader = Instance.new("Frame", recordPanel)
recordHeader.Size = UDim2.new(1, 0, 0, 46)
recordHeader.BackgroundColor3 = Color3.fromRGB(47, 47, 56)
recordHeader.BorderSizePixel = 0
recordHeader.ZIndex = 52
Instance.new("UICorner", recordHeader).CornerRadius = UDim.new(0, 12)
local recordTitle = Instance.new("TextLabel", recordHeader)
recordTitle.Size = UDim2.new(1, -176, 1, 0)
recordTitle.Position = UDim2.new(0, 14, 0, 0)
recordTitle.BackgroundTransparency = 1
recordTitle.Text = "대국 기보"
recordTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
recordTitle.Font = Enum.Font.GothamBold
recordTitle.TextSize = 16
recordTitle.TextXAlignment = Enum.TextXAlignment.Left
recordTitle.ZIndex = 53
local recordCountLabel = Instance.new("TextLabel", recordHeader)
recordCountLabel.Size = UDim2.new(0, 58, 1, 0)
recordCountLabel.Position = UDim2.new(1, -162, 0, 0)
recordCountLabel.BackgroundTransparency = 1
recordCountLabel.Text = "0수"
recordCountLabel.TextColor3 = Color3.fromRGB(180, 220, 210)
recordCountLabel.Font = Enum.Font.GothamBold
recordCountLabel.TextSize = 12
recordCountLabel.ZIndex = 53
local recordCloseButton = Instance.new("TextButton", recordHeader)
recordCloseButton.Size = UDim2.new(0, 34, 0, 32)
recordCloseButton.Position = UDim2.new(1, -42, 0.5, -16)
recordCloseButton.BackgroundColor3 = Color3.fromRGB(190, 65, 70)
recordCloseButton.Text = "X"
recordCloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
recordCloseButton.Font = Enum.Font.GothamBold
recordCloseButton.TextSize = 14
recordCloseButton.ZIndex = 54
Instance.new("UICorner", recordCloseButton).CornerRadius = UDim.new(0, 7)
recordCloseButton.MouseButton1Click:Connect(function()
recordOverlay.Visible = false
end)
local recordCopyButton = Instance.new("TextButton", recordHeader)
recordCopyButton.Size = UDim2.new(0, 52, 0, 32)
recordCopyButton.Position = UDim2.new(1, -100, 0.5, -16)
recordCopyButton.BackgroundColor3 = Color3.fromRGB(60, 130, 200)
recordCopyButton.Text = "복사"
recordCopyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
recordCopyButton.Font = Enum.Font.GothamBold
recordCopyButton.TextSize = 13
recordCopyButton.ZIndex = 54
Instance.new("UICorner", recordCopyButton).CornerRadius = UDim.new(0, 7)
local recordLineBox = Instance.new("TextBox", recordPanel)
recordLineBox.Position = UDim2.new(0, 12, 0, 52)
recordLineBox.Size = UDim2.new(1, -24, 0, 40)
recordLineBox.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
recordLineBox.BorderSizePixel = 0
recordLineBox.ClearTextOnFocus = false
recordLineBox.MultiLine = true
recordLineBox.TextWrapped = true
recordLineBox.ClipsDescendants = true
recordLineBox.Text = ""
recordLineBox.PlaceholderText = "한 줄 기보"
recordLineBox.TextColor3 = Color3.fromRGB(180, 220, 210)
recordLineBox.Font = Enum.Font.Code
recordLineBox.TextSize = 11
recordLineBox.TextXAlignment = Enum.TextXAlignment.Left
recordLineBox.TextYAlignment = Enum.TextYAlignment.Top
recordLineBox.ZIndex = 53
local recordScroll = Instance.new("ScrollingFrame", recordPanel)
recordScroll.Name = "AllMovesScroll"
recordScroll.Position = UDim2.new(0, 12, 0, 98)
recordScroll.Size = UDim2.new(1, -24, 1, -110)
recordScroll.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
recordScroll.BorderSizePixel = 0
recordScroll.ScrollBarThickness = 8
recordScroll.ScrollBarImageColor3 = Color3.fromRGB(170, 170, 185)
recordScroll.ScrollingDirection = Enum.ScrollingDirection.Y
recordScroll.Active = true
recordScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
recordScroll.ZIndex = 52
local ROW_HEIGHT = 18
local recordRows = {}
local function setRecordRows(lines)
for i, text in ipairs(lines) do
local row = recordRows[i]
if not row then
row = Instance.new("TextLabel", recordScroll)
row.Position = UDim2.new(0, 10, 0, 6 + (i - 1) * ROW_HEIGHT)
row.Size = UDim2.new(1, -24, 0, ROW_HEIGHT)
row.BackgroundTransparency = 1
row.TextColor3 = Color3.fromRGB(235, 235, 242)
row.Font = Enum.Font.Code
row.TextSize = 13
row.TextXAlignment = Enum.TextXAlignment.Left
row.TextTruncate = Enum.TextTruncate.AtEnd
row.ZIndex = 53
recordRows[i] = row
end
row.Text = text
row.Visible = true
end
for i = #lines + 1, #recordRows do recordRows[i].Visible = false end
recordScroll.CanvasSize = UDim2.new(0, 0, 0, #lines * ROW_HEIGHT + 12)
end
local confirmOverlay = Instance.new("Frame", mainFrame)
confirmOverlay.Size, confirmOverlay.Position, confirmOverlay.ZIndex = UDim2.new(1, 0, 1, -30), UDim2.new(0, 0, 0, 30), 30
confirmOverlay.BackgroundColor3, confirmOverlay.BackgroundTransparency, confirmOverlay.Visible = Color3.fromRGB(15, 15, 20), 0.35, false
local confirmBox = Instance.new("Frame", confirmOverlay)
confirmBox.Size, confirmBox.Position, confirmBox.ZIndex = UDim2.new(0, 190, 0, 95), UDim2.new(0.5, -95, 0.5, -47), 31
confirmBox.BackgroundColor3, confirmBox.BorderSizePixel = Color3.fromRGB(45, 45, 52), 0
Instance.new("UICorner", confirmBox).CornerRadius = UDim.new(0, 8)
local boxStroke = Instance.new("UIStroke", confirmBox)
boxStroke.Color, boxStroke.Thickness = Color3.fromRGB(90, 90, 105), 1.5
local confirmText = Instance.new("TextLabel", confirmBox)
confirmText.Size, confirmText.Position, confirmText.BackgroundTransparency, confirmText.ZIndex = UDim2.new(1, -16, 0, 42), UDim2.new(0, 8, 0, 8), 1, 32
confirmText.Text, confirmText.TextColor3, confirmText.Font, confirmText.TextSize = "초기화 하시겠습니까?", Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 13
local yesBtn = Instance.new("TextButton", confirmBox)
yesBtn.Size, yesBtn.Position, yesBtn.ZIndex = UDim2.new(0, 74, 0, 26), UDim2.new(0, 14, 1, -36), 32
yesBtn.BackgroundColor3, yesBtn.TextColor3, yesBtn.Font, yesBtn.TextSize, yesBtn.Text = Color3.fromRGB(210, 65, 65), Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 12, "예"
Instance.new("UICorner", yesBtn).CornerRadius = UDim.new(0, 6)
local noBtn = Instance.new("TextButton", confirmBox)
noBtn.Size, noBtn.Position, noBtn.ZIndex = UDim2.new(0, 74, 0, 26), UDim2.new(1, -88, 1, -36), 32
noBtn.BackgroundColor3, noBtn.TextColor3, noBtn.Font, noBtn.TextSize, noBtn.Text = Color3.fromRGB(85, 85, 95), Color3.fromRGB(255, 255, 255), Enum.Font.GothamBold, 12, "아니오"
Instance.new("UICorner", noBtn).CornerRadius = UDim.new(0, 6)
local dragging, dragInput, dragStart, startPos
topBar.InputBegan:Connect(function(input)
if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
dragging, dragStart, startPos = true, input.Position, mainFrame.Position
input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
end
end)
topBar.InputChanged:Connect(function(input)
if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then dragInput = input end
end)
UIS.InputChanged:Connect(function(input)
if input == dragInput and dragging then
local d = input.Position - dragStart
mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
end
end)
minButton.MouseButton1Click:Connect(function()
isMinimized = not isMinimized
applySize()
minButton.Text = isMinimized and "+" or "-"
end)
local dirs = {{1, 0}, {0, 1}, {1, 1}, {1, -1}}
local function checkWin(x, y, color)
for _, d in ipairs(dirs) do
local count = 1
for _, s in ipairs({1, -1}) do
local nx, ny = x + d[1] * s, y + d[2] * s
while nx >= 1 and nx <= BOARD_SIZE and ny >= 1 and ny <= BOARD_SIZE and board[nx][ny] == color do
count = count + 1
nx = nx + d[1] * s
ny = ny + d[2] * s
end
end
if color == 1 and count == 5 then return true end
if color == 2 and count >= 5 then return true end
end
return false
end
local calcToken = 0
local ruleState -- 현재 국면의 금수 판정용
local function updateForbiddenMarks()
ruleState = Engine.new()
ruleState.load(history)
for x = 1, BOARD_SIZE do
for y = 1, BOARD_SIZE do
cells[x][y].ForbiddenMark.Visible = not isGameOver and currentTurn == 1 and ruleState.forbidden(x, y)
end
end
end
local function updateLastMoveHighlight()
for x = 1, BOARD_SIZE do
for y = 1, BOARD_SIZE do
cells[x][y].Stone.LastStroke.Enabled = false
end
end
if #history > 0 then
local last = history[#history]
cells[last.x][last.y].Stone.LastStroke.Enabled = true
end
end
local function turnName()
return (currentTurn == 1) and "흑돌" or "백돌"
end
local function updateStatusText(customText, customColor)
if customText then
statusLabel.Text = customText
statusLabel.TextColor3 = customColor or Color3.fromRGB(255, 255, 255)
return
end
if isGameOver then return end
statusLabel.Text = turnName() .. " 차례"
statusLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
end
local function notation(move)
return string.sub(LETTERS, move.x, move.x) .. tostring(BOARD_SIZE + 1 - move.y)
end
local function recordLine()
local parts = {}
for i, move in ipairs(history) do parts[i] = notation(move) end
return table.concat(parts, " ")
end
local function parseBookMoves(sequence)
local moves = {}
for token in string.gmatch(sequence, "%S+") do
local normalized = string.upper(token)
local x = string.byte(normalized, 1) - string.byte("A") + 1
local row = tonumber(string.sub(normalized, 2))
if x >= 1 and x <= BOARD_SIZE and row and row >= 1 and row <= BOARD_SIZE then
moves[#moves + 1] = {
x = x,
y = BOARD_SIZE + 1 - row,
color = (#moves % 2 == 0) and 1 or 2
}
end
end
return moves
end
local OPENING_BOOK = {}
for i, raw in ipairs(OPENING_BOOK_RAW) do
OPENING_BOOK[i] = {
name = raw.name,
result = raw.result,
rule = raw.rule,
moves = parseBookMoves(raw.moves)
}
end
local function getBookCandidates(history_, color)
local result, seen = {}, {}
for _, record in ipairs(OPENING_BOOK) do
if #history_ < #record.moves then
local matches = true
for i, played in ipairs(history_) do
local reference = record.moves[i]
if not reference or played.x ~= reference.x or played.y ~= reference.y or played.color ~= reference.color then
matches = false
break
end
end
if matches then
local nextMove = record.moves[#history_ + 1]
if nextMove and nextMove.color == color then
local key = nextMove.x .. ":" .. nextMove.y
if not seen[key] then
seen[key] = true
result[#result + 1] = {x = nextMove.x, y = nextMove.y}
end
end
end
end
end
return result
end
local function addSequence(lines, moves)
for first = 1, #moves, 6 do
local parts = {}
for i = first, math.min(first + 5, #moves) do parts[#parts + 1] = notation(moves[i]) end
lines[#lines + 1] = table.concat(parts, " ")
end
end
local analysisOk, Analysis = pcall(function()
local TweenService = game:GetService("TweenService")
local evals = {} -- evals[n] = n수까지 둔 국면의 평가(흑 기준)
local shown = true
local camera = workspace.CurrentCamera
local below = camera ~= nil and camera.ViewportSize ~= nil and camera.ViewportSize.X < 480
local PANEL_W, PANEL_H = 172, 240
local WHITE_C, BLACK_C = Color3.fromRGB(235, 235, 235), Color3.fromRGB(28, 28, 32)
local TEXT_C, DIM_C = Color3.fromRGB(240, 240, 245), Color3.fromRGB(160, 160, 175)
local CLASS = {
brilliant = {mark = "!!", text = "탁월", color = Color3.fromRGB(27, 170, 166)},
best    = {mark = "★", text = "최선", color = Color3.fromRGB(40, 170, 90)},
great   = {mark = "!", text = "훌륭", color = Color3.fromRGB(60, 140, 200)},
good    = {mark = "✓", text = "좋음", color = Color3.fromRGB(100, 145, 90)},
inacc   = {mark = "?!", text = "부정확", color = Color3.fromRGB(200, 160, 40)},
mistake = {mark = "?", text = "실수", color = Color3.fromRGB(220, 120, 40)},
blunder = {mark = "??", text = "대실수", color = Color3.fromRGB(205, 55, 55)},
missed  = {mark = "✗", text = "놓친 승리", color = Color3.fromRGB(190, 80, 180)},
lost    = {mark = "-", text = "이미 불리한 필패 국면", color = Color3.fromRGB(95, 95, 105)},
}
local function make(class, parent, props)
local o = Instance.new(class)
for k, v in pairs(props) do o[k] = v end
o.Parent = parent
return o
end
local function label(parent, x, y, w, h, size, align)
return make("TextLabel", parent, {
Position = UDim2.new(0, x, 0, y), Size = UDim2.new(0, w, 0, h), BackgroundTransparency = 1,
Font = Enum.Font.GothamBold, TextSize = size, TextColor3 = TEXT_C, Text = "",
TextXAlignment = align or Enum.TextXAlignment.Left, ZIndex = 8,
})
end
local function round(o, r) make("UICorner", o, {CornerRadius = UDim.new(0, r)}) end
local bar = make("Frame", mainFrame, {
Position = UDim2.new(0, 1, 0, 40), Size = UDim2.new(0, 13, 0, 225),
BackgroundColor3 = WHITE_C, BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 6,
})
local fill = make("Frame", bar, {
Position = UDim2.new(0, 0, 0.5, 0), Size = UDim2.new(1, 0, 0.5, 0),
BackgroundColor3 = BLACK_C, BorderSizePixel = 0, ZIndex = 7,
})
make("Frame", bar, {
Position = UDim2.new(0, 0, 0.5, 0), Size = UDim2.new(1, 0, 0, 1),
BackgroundColor3 = Color3.fromRGB(230, 80, 80), BorderSizePixel = 0, ZIndex = 8,
})
local barBottom = label(bar, 0, 213, 13, 10, 7, Enum.TextXAlignment.Center)
local barTop = label(bar, 0, 2, 13, 10, 7, Enum.TextXAlignment.Center)
barTop.TextColor3 = BLACK_C
local badge = make("TextLabel", mainFrame, {
Size = UDim2.new(0, 13, 0, 13), BorderSizePixel = 0, Visible = false,
Font = Enum.Font.GothamBlack, TextSize = 8, TextColor3 = Color3.fromRGB(255, 255, 255), Text = "", ZIndex = 20,
})
round(badge, 7)
statusLabel.Size = UDim2.new(1, -234, 1, 0)
local toggle = make("TextButton", topBar, {
Position = UDim2.new(1, -227, 0.5, -10), Size = UDim2.new(0, 32, 0, 20), BorderSizePixel = 0,
BackgroundColor3 = Color3.fromRGB(27, 140, 137), TextColor3 = TEXT_C,
Font = Enum.Font.GothamBold, TextSize = 10, Text = "분석", ZIndex = 6,
})
round(toggle, 5)
local panel = make("Frame", mainFrame, {
Position = below and UDim2.new(0, 56, 0, 280) or UDim2.new(0, BASE_WIDTH, 0, 33),
Size = UDim2.new(0, PANEL_W, 0, PANEL_H), BackgroundColor3 = Color3.fromRGB(25, 25, 31),
BorderSizePixel = 0, ZIndex = 6,
})
round(panel, 6)
local scoreText = label(panel, 6, 2, 80, 24, 20)
local verdict = label(panel, 70, 3, 96, 14, 11, Enum.TextXAlignment.Right)
local depthText = label(panel, 70, 16, 96, 11, 8, Enum.TextXAlignment.Right)
depthText.TextColor3 = DIM_C
local rateText = label(panel, 6, 27, 160, 12, 9)
local moveBox = label(panel, 4, 41, 164, 17, 10, Enum.TextXAlignment.Center)
moveBox.BackgroundTransparency, moveBox.BorderSizePixel = 0, 0
round(moveBox, 4)
local bestText = label(panel, 6, 60, 160, 12, 9)
local lineText = label(panel, 6, 72, 160, 12, 9)
lineText.TextColor3 = DIM_C
lineText.TextTruncate = Enum.TextTruncate.AtEnd
local advice = label(panel, 6, 86, 160, 26, 10)
advice.TextWrapped = true
advice.TextColor3 = Color3.fromRGB(255, 220, 110)
local ROWS = {
{"five", "5 완성 자리"}, {"open4", "열린4·44 자리"}, {"f43", "4·3 자리"},
{"d33", "3·3 자리"}, {"four", "4 만들 자리"}, {"three", "열린3 만들 자리"},
}
label(panel, 112, 113, 26, 11, 9, Enum.TextXAlignment.Center).Text = "● 흑"
label(panel, 140, 113, 26, 11, 9, Enum.TextXAlignment.Center).Text = "○ 백"
local table_ = {}
for i, row in ipairs(ROWS) do
local name = label(panel, 6, 113 + i * 11, 100, 11, 9)
name.Text, name.TextColor3 = row[2], DIM_C
table_[row[1]] = {
label(panel, 112, 113 + i * 11, 26, 11, 9, Enum.TextXAlignment.Center),
label(panel, 140, 113 + i * 11, 26, 11, 9, Enum.TextXAlignment.Center),
}
end
local function makeGraph(parent, position, size, z)
local graph = make("Frame", parent, {
Position = position, Size = size,
BackgroundColor3 = Color3.fromRGB(200, 200, 205), BorderSizePixel = 0, ClipsDescendants = true, ZIndex = z,
})
make("Frame", graph, {
Position = UDim2.new(0, 0, 0.5, 0), Size = UDim2.new(1, 0, 0, 1),
BackgroundColor3 = Color3.fromRGB(230, 80, 80), BorderSizePixel = 0, ZIndex = z + 3,
})
return {frame = graph, columns = {}, dots = {}, z = z}
end
local panelGraph = makeGraph(panel, UDim2.new(0, 6, 0, 192), UDim2.new(0, 160, 0, 32), 8)
local accText = label(panel, 6, 226, 160, 12, 9)
local api = {}
function api.width()
return (shown and not below) and (BASE_WIDTH + PANEL_W + 6) or BASE_WIDTH
end
function api.height()
return (shown and below) and (280 + PANEL_H + 5) or 275
end
local function name(move) return move and notation(move) or "-" end
function api.classify(n)
local before, after, move = evals[n - 1], evals[n], history[n]
if not move or not after or not after.p then return nil end
if after.over == move.color then return CLASS.brilliant, 0 end
if not before or not before.p then return nil end
local black = move.color == 1
local wb = black and before.p or 1 - before.p
local wa = black and after.p or 1 - after.p
local sign = black and 1 or -1
local mateBefore = before.mate and before.mate * sign or 0
local mateAfter = after.mate and after.mate * sign or 0
local drop = math.max(0, wb - wa)
if mateAfter > 0 or after.likely == sign then return CLASS.brilliant, 0 end
if drop <= 0.10 and before.best and before.best.x == move.x and before.best.y == move.y then return CLASS.best, 0 end
if mateBefore < 0 then return CLASS.lost, nil end
if mateBefore > 0 and wa < 0.9 then return CLASS.missed, drop end
if mateAfter < 0 then return CLASS.blunder, drop end
if drop <= 0.02 then return CLASS.great, drop
elseif drop <= 0.05 then return CLASS.good, drop
elseif drop <= 0.10 then return CLASS.inacc, drop
elseif drop <= 0.20 then return CLASS.mistake, drop end
return CLASS.blunder, drop
end
function api.accuracy()
local total, count = {0, 0}, {0, 0}
for n = 1, #history do
local class, drop = api.classify(n)
if class and drop then
local a = 103.1668 * math.exp(-0.04354 * drop * 100) - 3.1669
local c = history[n].color
total[c] = total[c] + math.min(100, math.max(0, a))
count[c] = count[c] + 1
end
end
local function text(c) return count[c] > 0 and string.format("%d%%", math.floor(total[c] / count[c] + 0.5)) or "-" end
return "정확도  흑 " .. text(1) .. " · 백 " .. text(2)
end
local function verdictOf(e)
if e.over then return e.over == 0 and "무승부" or (e.over == 1 and "흑 승리" or "백 승리") end
if e.mate then return e.mate > 0 and "흑 필승" or "백 필승" end
if e.likely then return e.likely > 0 and "흑 승리 유력" or "백 승리 유력" end
local p = e.p
if p >= 0.9 then return "흑 승세" elseif p >= 0.7 then return "흑 우세" elseif p >= 0.57 then return "흑 약간 우세"
elseif p > 0.43 then return "호각" elseif p > 0.3 then return "백 약간 우세" elseif p > 0.1 then return "백 우세" end
return "백 승세"
end
local function adviceOf(e)
if e.over then return "대국이 끝났습니다." end
local t, me = e.threats, e.me
if not t then return "" end
local my, op = t[me], t[3 - me]
local who, other = me == 1 and "흑" or "백", me == 1 and "백" or "흑"
if my.five > 0 then return who .. "이 지금 5를 완성할 수 있어요!" end
if op.five >= 2 then return other .. "의 5 자리가 2곳! 막을 수 없어요." end
if op.five == 1 then return other .. "의 4! 반드시 막아야 해요." end
if my.open4 > 0 then return who .. ": 열린4(44)를 만들면 승리할 수 있어요." end
if e.mate and (e.mate > 0) == (me == 1) then return who .. "에게 연속 공격 승리가 있어요." end
if e.mate then return other .. "의 연속 공격을 막기 어려워요." end
if e.danger then return "추천 수로도 " .. other .. "의 강한 공격이 남아요." end
if e.likely and op.open4 == 0 then
if (e.likely > 0) == (me == 1) then return who .. "에게 이기는 공격 수순이 보여요." end
return other .. "의 공격 수순을 막기 어려워 보여요."
end
if op.open4 > 0 then return other .. "의 열린3! 막거나, 4로 선수를 잡으세요." end
if my.f43 > 0 then return who .. ": 4·3 자리가 있어요." end
if me == 2 and my.d33 > 0 then return "백: 3·3 자리가 있어요." end
if op.f43 > 0 then return other .. "의 4·3 자리를 조심하세요." end
if me == 1 and op.d33 > 0 then return "백의 3·3 자리를 조심하세요." end
return "급한 위협은 없어요. 모양을 넓힐 때예요."
end
local function setBar(p)
local size, position = UDim2.new(1, 0, p, 0), UDim2.new(0, 0, 1 - p, 0)
TweenService:Create(fill, TweenInfo.new(0.35), {Size = size, Position = position}):Play()
end
local function drawGraph(g)
local n = #history
local count = n + 1
local last = 0.5
for i = 0, n do
local column = g.columns[i + 1]
if not column then
column = make("Frame", g.frame, {BackgroundColor3 = BLACK_C, BorderSizePixel = 0, ZIndex = g.z + 1})
g.columns[i + 1] = column
g.dots[i + 1] = make("Frame", g.frame, {Size = UDim2.new(0, 4, 0, 4), BorderSizePixel = 0, ZIndex = g.z + 4, Visible = false})
round(g.dots[i + 1], 2)
end
local item = evals[i]
if item and item.p then last = item.p end
column.Position = UDim2.new(i / count, 0, 1 - last, 0)
column.Size = UDim2.new(1 / count, 1, last, 0)
column.Visible = true
local c = i > 0 and api.classify(i) or nil
local dot = g.dots[i + 1]
if c == CLASS.mistake or c == CLASS.blunder or c == CLASS.missed then
dot.BackgroundColor3 = c.color
dot.Position = UDim2.new((i + 0.5) / count, -2, math.max(0.06, math.min(0.94, 1 - last)), -2)
dot.Visible = true
else
dot.Visible = false
end
end
for i = n + 2, #g.columns do g.columns[i].Visible, g.dots[i].Visible = false, false end
end
recordScroll.Size = UDim2.new(0.56, -14, 1, -110)
local review = make("Frame", recordPanel, {
Position = UDim2.new(0.56, 4, 0, 98), Size = UDim2.new(0.44, -16, 1, -110),
BackgroundColor3 = Color3.fromRGB(20, 20, 25), BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 52,
})
local function cell(xScale, width, y, text, color)
local o = make("TextLabel", review, {
Position = UDim2.new(xScale, 4, 0, y), Size = UDim2.new(width, -4, 0, 13), BackgroundTransparency = 1,
Font = Enum.Font.GothamBold, TextSize = 10, TextColor3 = color or TEXT_C, Text = text,
TextXAlignment = xScale == 0 and Enum.TextXAlignment.Left or Enum.TextXAlignment.Center, ZIndex = 53,
})
return o
end
local reviewAccuracy = cell(0, 1, 4, "")
local reviewGraph = makeGraph(review, UDim2.new(0, 6, 0, 21), UDim2.new(1, -12, 0, 52), 53)
cell(0.5, 0.25, 77, "● 흑")
cell(0.75, 0.25, 77, "○ 백")
local ORDER = {"brilliant", "best", "great", "good", "inacc", "mistake", "blunder", "missed"}
local counters = {}
for i, key in ipairs(ORDER) do
local y = 78 + i * 13
cell(0, 0.5, y, CLASS[key].mark .. " " .. CLASS[key].text, CLASS[key].color)
counters[key] = {cell(0.5, 0.25, y, "0"), cell(0.75, 0.25, y, "0")}
end
function api.review()
local count = {}
for n = 1, #history do
local class = api.classify(n)
if class then
count[class] = count[class] or {0, 0}
local c = history[n].color
count[class][c] = count[class][c] + 1
end
end
for _, key in ipairs(ORDER) do
local v = count[CLASS[key]]
for c = 1, 2 do counters[key][c].Text = tostring(v and v[c] or 0) end
end
reviewAccuracy.Text = api.accuracy()
drawGraph(reviewGraph)
end
function api.render()
local n = #history
local e = evals[n]
panel.Visible = shown
toggle.BackgroundColor3 = shown and Color3.fromRGB(27, 140, 137) or Color3.fromRGB(80, 80, 90)
local known = e
if not (known and known.p) then known = evals[n - 1] end
if known and known.p then
local p = known.p
setBar(math.max(0.02, math.min(0.98, p)))
local text
if known.over then text = known.over == 0 and "0.0" or (known.over == 1 and "흑승" or "백승")
elseif known.mate then text = (known.mate > 0 and "흑 M" or "백 M") .. math.abs(known.mate)
elseif known.likely then text = known.likely > 0 and "흑 유력" or "백 유력"
else text = string.format("%+.1f", known.score / 100) end
scoreText.Text = text
local short = known.over and "끝" or known.mate and ("M" .. math.abs(known.mate)) or known.likely and "!!" or string.format("%.1f", math.min(99, math.abs(known.score / 100)))
barBottom.Text = p >= 0.5 and short or ""
barTop.Text = p < 0.5 and short or ""
verdict.Text = verdictOf(known)
local black = math.floor(p * 100 + 0.5)
rateText.Text = "예상 승률   흑 " .. black .. "%  ·  백 " .. (100 - black) .. "%"
else
setBar(0.5)
scoreText.Text, verdict.Text, rateText.Text, barBottom.Text, barTop.Text = "0.0", "분석 중", "", "", ""
end
if e and e.p then
depthText.Text = e.done and ("깊이 " .. e.depth .. " · 완료") or ("깊이 " .. e.depth .. " · 읽는 중…")
bestText.Text = e.over and "" or ((e.me == 1 and "흑" or "백") .. " 추천: " .. name(e.best))
lineText.Text = (e.line and e.line ~= "") and ("예상 " .. e.line) or ""
else
depthText.Text, bestText.Text, lineText.Text = "읽는 중…", "", ""
end
advice.Text = e and adviceOf(e) or ""
local class, drop = nil, nil
if n > 0 then class, drop = api.classify(n) end
if class then
local move = history[n]
local text = (move.color == 1 and "● " or "○ ") .. notation(move) .. "  " .. class.mark .. " " .. class.text
if drop and drop >= 0.05 then
text = text .. string.format("  -%d%%", math.floor(drop * 100 + 0.5))
local before = evals[n - 1]
if before.best and (before.best.x ~= move.x or before.best.y ~= move.y) then
bestText.Text = "직전 최선: " .. notation(before.best) .. "  |  " .. bestText.Text
end
end
moveBox.Text, moveBox.BackgroundColor3 = text, class.color
badge.Text, badge.BackgroundColor3 = class.mark, class.color
badge.Position = UDim2.new(0, 30 + (move.x - 1) * 15 + 8, 0, 40 + (move.y - 1) * 15 - 4)
badge.Visible = class ~= CLASS.lost
else
moveBox.Text = n > 0 and (notation(history[n]) .. "  평가 중…") or "첫 수를 두세요"
moveBox.BackgroundColor3 = Color3.fromRGB(55, 55, 66)
badge.Visible = false
end
local threats = e and e.threats
for _, row in ipairs(ROWS) do
for c = 1, 2 do
local cell = table_[row[1]][c]
local v = threats and threats[c][row[1]]
if row[1] == "d33" and c == 1 then
cell.Text, cell.TextColor3 = "금", Color3.fromRGB(220, 80, 80)
else
cell.Text = v and tostring(v) or "·"
cell.TextColor3 = (v and v > 0 and row[1] ~= "three" and row[1] ~= "four") and Color3.fromRGB(255, 200, 80) or TEXT_C
end
end
end
drawGraph(panelGraph)
accText.Text = api.accuracy()
if recordOverlay.Visible then api.review() end
end
function api.update(n, me, info, threats, done)
local sign = me == 1 and 1 or -1
local e = {me = me, threats = threats, done = done}
if info and (info.score or info.mate) then
e.depth, e.best, e.line = info.depth, info.best, info.line
e.danger = info.danger
if info.mate then
e.mate = info.mate * sign
e.p = e.mate > 0 and 1 or 0
e.score = e.mate > 0 and 3000 or -3000
else
e.score = math.max(-3000, math.min(3000, info.score)) * sign
e.p = 1 / (1 + math.exp(-e.score / 200))
if math.abs(info.score) > 9000000 then
e.likely = info.score * sign > 0 and 1 or -1
e.p = e.likely > 0 and 0.97 or 0.03
end
local prev, move = evals[n - 1], history[n]
local mover = move and (move.color == 1 and 1 or -1)
if not e.mate and move and prev and prev.mate and prev.mate * mover > 1
and prev.best and prev.best.x == move.x and prev.best.y == move.y then
e.mate = mover * (math.abs(prev.mate) - 1)
e.p, e.score = mover > 0 and 1 or 0, mover * 3000
end
if not e.mate and not e.likely and move and prev and prev.likely == mover
and prev.best and prev.best.x == move.x and prev.best.y == move.y then
e.likely, e.score = prev.likely, prev.score
e.p = prev.p
end
end
end
evals[n] = e
api.render()
end
function api.gameOver(n, winner)
evals[n] = {over = winner, me = winner, depth = 0, done = true,
p = winner == 0 and 0.5 or (winner == 1 and 1 or 0), score = 0}
api.render()
end
function api.clearFrom(n)
for i = n, 225 do evals[i] = nil end
end
function api.reset()
evals = {}
badge.Visible = false
end
toggle.MouseButton1Click:Connect(function()
if isMinimized then return end
shown = not shown
mainFrame.Size = UDim2.new(0, api.width(), 0, api.height())
api.render()
end)
mainFrame.Size = UDim2.new(0, api.width(), 0, api.height())
mainFrame.Position = UDim2.new(0.5, -math.floor(api.width() / 2), 0.5, -137)
return api
end)
if not analysisOk then
report("분석 패널 오류: " .. tostring(Analysis))
local function nothing() end
Analysis = {
width = function() return BASE_WIDTH end, height = function() return 275 end,
accuracy = function() return "" end, classify = nothing, render = nothing,
update = nothing, gameOver = nothing, review = nothing, clearFrom = nothing, reset = nothing,
}
end
analysisSize = Analysis
local function updateRecord()
local lines = {}
if #history == 0 then
lines[#lines + 1] = "아직 기록된 수가 없습니다."
else
lines[#lines + 1] = "  #   ● 흑       ○ 백"
local function marked(n)
local class = Analysis.classify(n)
return string.format("%-4s", notation(history[n])) .. (class and class.mark or "")
end
for i = 1, #history, 2 do
local black, white = marked(i), history[i + 1] and marked(i + 1) or ""
local pad = string.rep(" ", math.max(1, 11 - utf8.len(black)))
lines[#lines + 1] = string.format("%3d   ", (i + 1) / 2) .. black .. pad .. white
end
end
lines[#lines + 1] = ""
lines[#lines + 1] = "── AI 참고 기보 " .. tostring(#OPENING_BOOK) .. "개 ──"
for _, record in ipairs(OPENING_BOOK) do
lines[#lines + 1] = ""
lines[#lines + 1] = record.name
lines[#lines + 1] = record.result .. " · " .. record.rule
addSequence(lines, record.moves)
end
recordCountLabel.Text = tostring(#history) .. "수"
recordLineBox.Text = recordLine()
setRecordRows(lines)
Analysis.review()
end
recordButton.MouseButton1Click:Connect(function()
updateRecord()
recordOverlay.Visible = true
recordScroll.CanvasPosition = Vector2.new(0, 0)
end)
recordCopyButton.MouseButton1Click:Connect(function()
if setclipboard then
setclipboard(recordLine())
recordCopyButton.Text = "완료"
task.delay(1.5, function() recordCopyButton.Text = "복사" end)
else
recordLineBox:CaptureFocus()
recordLineBox.SelectionStart = 1
recordLineBox.CursorPosition = #recordLineBox.Text + 1
end
end)
local function updateHint()
updateRecord()
if isGameOver and #history > 0 then print("[오목 기보] " .. recordLine()) end
calcToken = calcToken + 1
local myToken = calcToken
for x = 1, BOARD_SIZE do
for y = 1, BOARD_SIZE do cells[x][y].HintRing.Visible = false end
end
updateForbiddenMarks()
Analysis.render()
if isGameOver then return end
updateStatusText("수읽기 중...", Color3.fromRGB(200, 170, 255))
local selectedMode = MODES[modeIndex]
local budget = selectedMode.budget
task.spawn(function()
task.wait() -- 방금 둔 돌이 화면에 먼저 보이도록
if myToken ~= calcToken then return end
local engine = Engine.new(function() return myToken ~= calcToken end)
engine.load(history)
local ply, me = #history, currentTurn
local threats = engine.threats and engine.threats()
if threats then
Analysis.update(ply, me, nil, threats, false)
engine.onProgress = function(info)
if myToken == calcToken then
Analysis.update(ply, me, info, threats, false)
local best = info.best
if info.depth == 0 and best and board[best.x][best.y] == 0 then cells[best.x][best.y].HintRing.Visible = true end
end
end
end
local bookCandidates = getBookCandidates(history, currentTurn)
local bx, by, mateIn = engine.think(
currentTurn,
budget,
selectedMode.maxDepth or 30,
selectedMode.style,
bookCandidates
)
if myToken ~= calcToken or isGameOver then return end
if threats then Analysis.update(ply, me, engine.info, threats, true) end
if not _engineInitOk then
updateStatusText("엔진 오류 · 콘솔 확인", Color3.fromRGB(255, 120, 120))
elseif mateIn then
updateStatusText(turnName() .. " M+" .. tostring(mateIn), Color3.fromRGB(255, 220, 75))
else
updateStatusText()
end
if bx and by and board[bx][by] == 0 then
cells[bx][by].HintRing.Visible = true
end
end)
end
local function initGame()
calcToken = calcToken + 1
if not isGameOver and #history > 0 then print("[오목 기보] " .. recordLine()) end
isGameOver, currentTurn, history = false, 1, {}
confirmOverlay.Visible = false
Analysis.reset()
for x = 1, BOARD_SIZE do
board[x] = {}
for y = 1, BOARD_SIZE do
board[x][y] = 0
cells[x][y].Stone.Visible = false
cells[x][y].Stone.LastStroke.Enabled = false
cells[x][y].HintRing.Visible = false
cells[x][y].ForbiddenMark.Visible = false
end
end
updateStatusText()
updateHint()
end
local function undoMove()
if confirmOverlay.Visible or #history == 0 then return end
local last = table.remove(history)
board[last.x][last.y] = 0
cells[last.x][last.y].Stone.Visible = false
isGameOver = false
currentTurn = last.color
updateLastMoveHighlight()
updateHint()
end
modeButton.MouseButton1Click:Connect(function()
if confirmOverlay.Visible then return end
modeIndex = (modeIndex % #MODES) + 1
local m = MODES[modeIndex]
modeButton.Text = m.name
modeButton.BackgroundColor3 = m.color
updateHint()
end)
resetButton.MouseButton1Click:Connect(function()
if isMinimized then
isMinimized = false
applySize()
minButton.Text = "-"
end
confirmOverlay.Visible = true
end)
yesBtn.MouseButton1Click:Connect(function()
initGame()
end)
noBtn.MouseButton1Click:Connect(function()
confirmOverlay.Visible = false
end)
for y = 1, BOARD_SIZE do
for x = 1, BOARD_SIZE do
if not cells[x] then cells[x] = {} end
local btn = Instance.new("TextButton", boardFrame)
btn.LayoutOrder, btn.BackgroundTransparency, btn.Text, btn.ZIndex = (y - 1) * BOARD_SIZE + x, 1, "", 10
local h = Instance.new("Frame", btn)
h.Size, h.Position, h.BorderSizePixel, h.BackgroundColor3, h.ZIndex = UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0.5, 0), 0, Color3.fromRGB(60, 40, 20), 11
local v = Instance.new("Frame", btn)
v.Size, v.Position, v.BorderSizePixel, v.BackgroundColor3, v.ZIndex = UDim2.new(0, 1, 1, 0), UDim2.new(0.5, 0, 0, 0), 0, Color3.fromRGB(60, 40, 20), 11
if (x == 4 or x == 8 or x == 12) and (y == 4 or y == 8 or y == 12) then
local dot = Instance.new("Frame", btn)
dot.Size, dot.Position, dot.BorderSizePixel, dot.BackgroundColor3, dot.ZIndex = UDim2.new(0, 3, 0, 3), UDim2.new(0.5, -1.5, 0.5, -1.5), 0, Color3.fromRGB(40, 25, 10), 12
Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)
end
local stone = Instance.new("Frame", btn)
stone.Name, stone.Size, stone.Position, stone.Visible, stone.ZIndex = "Stone", UDim2.new(0.84, 0, 0.84, 0), UDim2.new(0.08, 0, 0.08, 0), false, 13
Instance.new("UICorner", stone).CornerRadius = UDim.new(1, 0)
local lastStroke = Instance.new("UIStroke", stone)
lastStroke.Name, lastStroke.Color, lastStroke.Thickness, lastStroke.Enabled = "LastStroke", Color3.fromRGB(255, 45, 45), 1.8, false
local hint = Instance.new("Frame", btn)
hint.Name, hint.Size, hint.Position, hint.Visible, hint.ZIndex = "HintRing", UDim2.new(0.8, 0, 0.8, 0), UDim2.new(0.1, 0, 0.1, 0), false, 14
hint.BackgroundColor3, hint.BackgroundTransparency = Color3.fromRGB(50, 220, 100), 0.5
Instance.new("UICorner", hint).CornerRadius = UDim.new(1, 0)
local forbiddenMark = Instance.new("TextLabel", btn)
forbiddenMark.Name, forbiddenMark.Size, forbiddenMark.BackgroundTransparency, forbiddenMark.Visible, forbiddenMark.ZIndex = "ForbiddenMark", UDim2.new(1, 0, 1, 0), 1, false, 15
forbiddenMark.Text, forbiddenMark.TextColor3, forbiddenMark.Font, forbiddenMark.TextSize = "✕", Color3.fromRGB(220, 30, 30), Enum.Font.GothamBlack, 12
cells[x][y] = btn
btn.MouseButton1Click:Connect(function()
if confirmOverlay.Visible or isGameOver or board[x][y] ~= 0 then return end
if currentTurn == 1 and ruleState.forbidden(x, y) then
updateStatusText("흑돌 금수!", Color3.fromRGB(255, 100, 100))
return
end
board[x][y] = currentTurn
table.insert(history, {x = x, y = y, color = currentTurn})
Analysis.clearFrom(#history)
stone.BackgroundColor3 = (currentTurn == 1) and Color3.fromRGB(20, 20, 20) or Color3.fromRGB(245, 245, 245)
stone.Visible = true
updateLastMoveHighlight()
if checkWin(x, y, currentTurn) then
isGameOver = true
Analysis.gameOver(#history, currentTurn)
updateHint()
updateStatusText(((currentTurn == 1) and "흑돌" or "백돌") .. " 승리!", Color3.fromRGB(100, 255, 130))
return
end
currentTurn = (currentTurn == 1) and 2 or 1
if #history >= BOARD_SIZE * BOARD_SIZE then
isGameOver = true
Analysis.gameOver(#history, 0)
updateHint()
updateStatusText("무승부")
return
end
updateHint()
end)
end
end
undoButton.MouseButton1Click:Connect(undoMove)
local _startupOk, _startupError = pcall(initGame)
if not _startupOk then
warn("[오목 AI] 초기 GUI/게임 준비 오류: " .. tostring(_startupError))
statusLabel.Text = "GUI 실행됨 · 초기화 오류"
statusLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
end
end, debug.traceback)
if not mainOk then
report("실행 오류: " .. tostring(mainError))
elseif not bootFailed and bootGui then
bootGui:Destroy()
end
-- ===== 파일 끝 =====
