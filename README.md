# test
testendo
public class TesteComPolimorfismo { 

public static void main(String[] args) { 

  Animal a1 = new Gato();
  Animal a2 = new Cachorro();
  a1.fazerBarulho();
  a2.fazerBarulho();
 }public class Gato extends Animal{
 public void fazerBarulho() { 

   System.out.println('miau');
 }
}
public class Cachorro extends Animal{
  public void fazerBarulho() {

    System.out.println('au au');
 }import java.util.ArrayList;

import java.util.List;

class Animal{
 public void fazerBarulho () {

  System.out.println('Animal fazendo barulho');
 }
} 

class Gato extends Animal{
 public void fazerBarulho() {

  System.out.println('miau');
 }
}
class Cachorro extends Animal{
 public void fazerBarulho() {

  System.out.println('au au');
 }
}

public class Polimorfismo {

 public static void main(String[] args) {

  List animais = new ArrayList<>();
  animais.add(new Gato());
  animais.add(new Gato());
  animais.add(new Cachorro());
  for (Animal animal : animais)
   //polimorfismo dinâmico aqui
   //em tempo de execução, a JVM decide qual
   //método chamar em função do tipo do objeto
   animal.fazerBarulho();
    }
      
} { (texto)








} 
}
