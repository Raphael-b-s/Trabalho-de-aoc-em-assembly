#text
.data
	t: .asciiz "Digite um numero "
	r1: .asciiz " numero primo posterior \n"
	r2: .asciiz " numero primo anterior \n"
	e1: .asciiz "numero tem que estar entre 1 e 50.000 \n"

.text
.main
	#erros para loop, error para numeros maiores que 50.000 e menores que 1
	j input
	error:
		li $v0, 4
		la $a0, e1
		syscall
		j input
	
	input:
	#pega o numero
		li $v0, 4
		la $a0, t
		syscall
	
		li $v0, 5
		syscall
	#coloca o numero em $t0
		move $t0, $v0
	#Check para maior de 50.000 e menor que 1
		
		bge $t0, 50000 error
		blt $t0, 1 error
		

	#$t1 maior | $t2 menor
		add $t3, $zero, 1
		add $t1, $t0, 1
		sub $t2, $t0, 1 
	#branches de calculo
	#calculo do numero primo maior
	calcMaior:
		add $t3, $t3, 1
		div $t9, $t1, $t3
		mfhi $t4
		beq $t3, $t0 primoMaior
		bne $t4, 0 calcMaior
		beq $t4, 0 almenta 
	almenta:	
		add $t3, $zero, 2
		add $t1, $t1, 1
		j calcMaior
	#mostra a mensagem do primo posterior
	primoMaior:
		li, $v0, 1
		move, $a0, $t1
		syscall
		
		li $v0, 4
		la $a0, r1
		syscall
	
		add $t3, $zero, 1
	calcMenor:
		add $t3, $t3, 1 #vira dois aqui
		div $t9, $t2, $t3
		mfhi $t4
		beq $t3, $t2 primoMenor 
		bne $t4, 0 calcMenor
		beq $t4, 0 diminue 
	diminue:	
		add $t3, $zero, 2
		sub $t2, $t2, 1
		j calcMenor
	#mostra o resultado do primo anterior
	primoMenor:
		li, $v0, 1
		move, $a0, $t2
		syscall
		
		li $v0, 4
		la $a0, r2
		syscall
	
	
	
